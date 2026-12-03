# Bloco 4: Documentação final da pipeline DevSecOps

**Paulo Sergio Mendes Taciano** · Trilha DevSecOps (SACI) · Aplicação-alvo: API de Tarefas (Node.js/Express)

- **Aplicação publicada:** https://devsecops-trilha-paulo-taciano.onrender.com (saúde em [`/health`](https://devsecops-trilha-paulo-taciano.onrender.com/health))
- **Repositório:** https://github.com/pauloosmt/-devsecops-trilha-paulo-taciano
- **Execuções da pipeline:** https://github.com/pauloosmt/-devsecops-trilha-paulo-taciano/actions

---

## 1. Visão geral da pipeline

O workflow [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) roda no GitHub Actions a cada `push` e `pull_request`, com quatro jobs em paralelo. O deploy no Render só acontece para commits da `main` com os checks aprovados.

```mermaid
flowchart LR
    A[push / pull_request] --> B[build]
    A --> C[sast: Semgrep]
    A --> D[trivy: dependências e imagem]
    A --> E[gitleaks: segredos]
    B --> F{Todos verdes na main?}
    C --> F
    D --> F
    E --> F
    F -- sim --> G[Deploy automático no Render]
    F -- não --> H[Sem deploy: versão anterior segue no ar]
```

| Job | Função | Falha quando |
|-----|--------|--------------|
| `build` | Instala as dependências com `npm ci` (Node 20) | A instalação falha ou o lockfile está fora de sincronia |
| `sast` | Análise estática do código com Semgrep | Há achado de severidade `ERROR` |
| `trivy` | Dependências, build da imagem e scan da imagem | Há CVE com correção disponível acima do limite |
| `gitleaks` | Busca segredos nos commits | Um segredo é detectado |

Um gate funciona pelo **código de saída**: quando a ferramenta encontra algo acima do limite, termina com erro, o job fica vermelho e o avanço é interrompido.

---

## 2. Os gates: o que verificam e por que foram configurados assim

### 2.1 Semgrep (SAST)

```
semgrep scan --config auto --severity ERROR --error app/
```

**Verifica** o código-fonte e o Dockerfile sem executar a aplicação: injeções, uso de `eval`, execução de comandos e container como root, entre outros.

| Escolha | Motivo |
|---------|--------|
| Imagem oficial `semgrep/semgrep` | Dispensa instalação no runner |
| `--config auto` | Seleciona regras da comunidade conforme as linguagens do projeto |
| `--severity ERROR` | Bloqueia o que é grave, sem travar o fluxo com alertas menores |
| `--error` | Retorna erro quando há achado. É o que transforma o scan em gate |

### 2.2 Trivy (SCA e imagem)

| Etapa | Alvo | Severidade que bloqueia |
|-------|------|-------------------------|
| SCA (`scan-type: fs`) | Dependências em `app/` | `HIGH` e `CRITICAL` |
| `docker build` | Gera a imagem do commit | Erro de build |
| Scan da imagem | Sistema operacional e pacotes da imagem | `CRITICAL` |

| Escolha | Motivo |
|---------|--------|
| `exit-code: 1` | Faz o achado derrubar o job |
| `ignore-unfixed: true` | Não bloqueia por CVE sem correção publicada, que não teria ação imediata |
| `HIGH` nas dependências | São escolhas diretas do projeto, e atualizar costuma ser simples |
| `CRITICAL` na imagem | Tolerância maior para pacotes do sistema operacional, priorizando o risco mais grave |

### 2.3 Gitleaks (segredos)

**Verifica** se há senhas, tokens ou chaves nos commits.

| Escolha | Motivo |
|---------|--------|
| `gitleaks/gitleaks-action@v2` | Action oficial da ferramenta |
| `fetch-depth: 0` | Baixa o histórico, para que o intervalo de commits analisado esteja disponível |
| `GITHUB_TOKEN` | Token temporário usado para consultar os commits do pull request |

Em `push` e `pull_request`, a action analisa **os commits daquele evento**, e não o histórico inteiro.

---

## 3. Vulnerabilidades encontradas e correções

### 3.1 Código e Dockerfile (Semgrep, Bloco 2)

| Vulnerabilidade | Onde | Risco | Correção |
|-----------------|------|-------|----------|
| Container como root | `app/Dockerfile` | Quem comprometesse a aplicação teria root no container | `USER node` e `COPY --chown=node:node` |
| Injeção de comando | `routes/network.js` | O parâmetro `host` era concatenado em um comando de shell | `execFile` com argumentos separados e validação com `net.isIP` |
| Injeção de código (`eval`) | `routes/tasks.js` | Execução de JavaScript arbitrário no servidor | Filtro estruturado por `owner` e `done` |

### 3.2 Imagem e dependências (Trivy, Bloco 3)

| Vulnerabilidade | Severidade | Correção |
|-----------------|------------|----------|
| Base `node:14` (Debian 10, sem suporte): 16 CVEs, em pacotes como `git`, Python e `openssh-client` | CRITICAL | Troca para `node:20-alpine` e `npm ci --omit=dev` |
| `tar` (CVE-2026-59873), vindo do npm embutido na imagem | CRITICAL | Remoção do npm da imagem final, pois não é usado em execução |
| `jsonwebtoken` 8.5.1 (CVE-2022-23539) | HIGH | Atualização para `^9.0.2` |
| `lodash` 4.17.15 (CVE-2020-8203, CVE-2021-23337, NSWG-ECO-516) | HIGH | Atualização para 4.17.21 |
| `lodash` 4.17.21 (CVE-2026-4800) | HIGH | Atualização para `^4.18.0` |
| `body-parser` 1.20.8 (CVE-2026-111181), dependência transitiva do Express | HIGH | `overrides` no `package.json` forçando a 1.20.9 |

### 3.3 Segredos no código (revisão manual, Bloco 3)

`app/src/config.js` continha `JWT_SECRET` e chaves AWS escritos no código. Os valores passaram a ser lidos de variáveis de ambiente.

- O Gitleaks **não detectou** esses valores: a chave AWS é a de exemplo da própria AWS e o segredo genérico não casou com as regras padrão. É um falso negativo, coberto pela revisão manual.
- Os valores antigos **continuam no histórico do git**. Com credenciais reais, seria obrigatório revogá-las e rotacioná-las.

### 3.4 Falhas encontradas por teste manual (revisão final)

Estas duas falhas existiam **com a pipeline verde** e foram reproduzidas em um container local.

| Vulnerabilidade | Prova | Correção |
|-----------------|-------|----------|
| **Path traversal** em `GET /api/files/:filename` | `/api/files/..%2Fsrc%2Fconfig.js` devolvia o código-fonte. Também era possível ler `/etc/passwd` e as variáveis de ambiente do processo | O caminho é resolvido e precisa continuar dentro de `uploads/`. Caso contrário, resposta 400 |
| **Mass assignment** em `PATCH /api/tasks/:id` | Era possível trocar o `id` e criar campos como `admin` | Lista de campos permitidos (`title`, `done`, `owner`) com validação de tipo |

Depois da correção, 29 testes manuais de requisições, entre uso normal e tentativas de ataque, tiveram o resultado esperado no container local.

---

## 4. Deploy automático no Render

| Item | Configuração |
|------|--------------|
| Tipo de serviço | Web Service com Docker, plano gratuito |
| Origem | Branch `main` do repositório, usando o [`app/Dockerfile`](../app/Dockerfile) |
| Auto-Deploy | **After CI Checks Pass** |
| Porta | A aplicação usa a variável `PORT` fornecida pelo Render |
| Segredos | Variáveis cadastradas em **Environment**, fora do repositório |
| Verificação | `GET /health` retorna `{"status":"ok"}` |

**Fluxo:** merge na `main` → GitHub Actions executa os quatro jobs → com todos aprovados, o Render constrói a imagem e publica. Se algum falha, não há novo deploy.

**Prova do bloqueio:**

1. Um commit com a imagem vulnerável (`FROM node:14`) foi mergeado na `main` de propósito. A pipeline falhou (run #19) e o Render **não criou deploy**.
2. Após o revert, a pipeline passou (run #22) e o deploy foi liberado.

No plano gratuito, o serviço hiberna após um período sem tráfego. A primeira requisição depois disso pode levar 50 segundos ou mais.

---

## 5. Evidências

| Evidência | Arquivo |
|-----------|---------|
| Pipeline e achados do Semgrep (Bloco 2) | [prints do Bloco 2](../bloco2/docs/prints-bloco2/) |
| Trivy bloqueando a imagem `node:14` | [print 01](../bloco3/prints/01-trivy-imagem-vermelho-debian-cves-parte1.png) |
| Trivy bloqueando dependências | [print 04](../bloco3/prints/04-trivy-sca-vermelho-6-high.png) |
| Pipeline verde com todos os gates | [print 06](../bloco3/prints/06-pipeline-verde-run12-todos-gates.png) |
| Pipeline vermelha na `main` | [print 09](../bloco3/prints/09-actions-main-run19-vermelho.png) |
| Render sem deploy do commit vermelho | [print 10](../bloco3/prints/10-render-events-sem-deploy-do-commit-vermelho.png) |
| Deploy liberado após o revert | [print 11](../bloco3/prints/11-render-events-deploy-apos-revert.png) |

---

## 6. Limitações e próximos passos

| Limitação | Próximo passo |
|-----------|---------------|
| A proteção da `main` exige apenas `build` e `sast` para o merge | Tornar `trivy` e `gitleaks` obrigatórios |
| O gate da imagem considera só `CRITICAL`. Um scan local mostrou achados `HIGH` com correção disponível | Atualizar a base e passar o gate para `HIGH` |
| O Node 20 encerrou o suporte em abril de 2026 | Migrar para uma versão LTS suportada |
| O Gitleaks não varre todo o histórico em `push` e `pull_request` | Agendar uma varredura completa e criar regras próprias |
| Não há DAST nem testes automatizados | Incluir OWASP ZAP e testes das rotas, inclusive dos ataques corrigidos |
| A API não tem autenticação nem limite de requisições | Autenticar as rotas de escrita e aplicar rate limit |
| Actions fixadas por tag | Fixar por SHA do commit e ativar o Dependabot |

**Principal aprendizado:** pipeline verde não significa aplicação segura. As ferramentas cobrem o que suas regras alcançam, e a revisão e o teste manual continuam necessários.
