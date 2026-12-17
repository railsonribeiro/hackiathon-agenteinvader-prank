# siscritico.agenteinvader.com.br — Demonstração de conscientização de segurança

> ⚠️ **Uso ético — leia antes de reutilizar.** Este é um projeto de
> conscientização, publicado **apenas para fins educativos**. A página foi
> deliberadamente construída para **não coletar o conteúdo** dos campos do
> formulário (veja `apps/front-end/api/submit.js`: guarda só contadores
> agregados, nunca o que é digitado). Reaproveitar este código para capturar
> dados reais de pessoas, se passar por uma organização ou aplicar golpes é
> abuso — e, dependendo do caso, crime. Se usar como referência, **mantenha a
> tela de revelação** e o aviso de que é uma simulação.

Página simples que demonstra, de forma segura, **o risco de divulgar links que apontam para domínios não registrados**.

Quando alguém abre a página, ela mostra por alguns segundos uma tela sombria de "sistema restrito" e, em seguida, **revela a lição**: aquele domínio estava livre e qualquer pessoa — inclusive um golpista — poderia ter registrado e colocado no ar uma página falsa para roubar dados.

A página mostra um **formulário de "validação"** (crachá, placa, sala etc.) só como encenação: o participante acha que vai destravar algo e, ao confirmar, recebe o aviso de que foi uma simulação. Quem **desconfia e não preenche** também chega à revelação: um cronômetro de urgência de 5 minutos, ao esgotar, mostra a mesma lição com o aviso **"Você não caiu"** — assim quem percebeu o golpe entende do que se tratava e pode dar sua opinião.

## Como era a simulação

![Demonstração: o participante preenche o formulário de "validação", clica em Confirmar, vê a animação de verificação e chega à tela de revelação](docs/demo-simulacao.gif)

*Gravação da página como ela funcionava durante o Hackathon (até 25/11/2026): o participante preenche o formulário, clica em **Confirmar e desbloquear acesso**, vê a animação de "validação" e cai na tela que revela que tudo era uma simulação. Hoje o endereço mostra só a página de encerramento.*

> ⚠️ **O que esta página NÃO faz:** ela **não lê nem guarda o conteúdo** do que é digitado no formulário. O que é registrado: dois contadores (quantas pessoas **abriram** a página e quantas **clicaram em confirmar**), a **localização agregada** do acesso (país/região/cidade, dos cabeçalhos de geo do Vercel) e, por envio, **apenas quantos dos 4 campos batiam com os dados do PDF** (um número de 0 a 4, calculado no próprio navegador) — para medir quem preencheu com os dados do PDF do hackathon. Os valores digitados **nunca saem do navegador**. **Nenhum IP** e nada que identifique a pessoa — é analytics agregado, fora do escopo de dado pessoal.

---

## Estrutura (monorepo com npm workspaces)

```
.
├── apps/
│   └── front-end/        # o site + as funções /api (deploy no Vercel)
│       ├── index.html / app.js / styles.css
│       ├── dashboard.html / dashboard.js / dashboard.css
│       ├── api/          # funções serverless (hit, metrics)
│       ├── lib/          # cliente Supabase
│       └── vercel.json
├── supabase/             # migrations do banco (aplicadas pelo CI)
├── .github/workflows/    # CI que roda as migrations
└── package.json          # raiz do workspace
```

Novos apps (ex.: `apps/api`, `apps/admin`) entram em `apps/*` e o workspace os reconhece automaticamente.

## O que tem aqui

Os caminhos abaixo são relativos a `apps/front-end/`.

| Rota | Arquivo | O que é |
|------|---------|---------|
| `/` | `index.html` + `app.js` | Página de demonstração (isca + revelação) |
| `/dashboard` | `dashboard.html` + `dashboard.js` | Painel de métricas de acessos |
| `/encerrado` | `encerrado.html` | Página de "Simulação encerrada" — vira o destino de `/` depois do fim do Hackathon (ver abaixo) |
| `/api/hit` | `api/hit.js` | Conta um acesso (abertura da página) |
| `/api/submit` | `api/submit.js` | Conta um clique em "Confirmar" (máx. 1 por IP, sem guardar o IP) e registra só quantos dos 4 campos batiam com os dados do PDF (0–4, comparado no navegador) — nunca o conteúdo |
| `/api/event` | `api/event.js` | Conta estágios do funil: o cronômetro esgotou sem o formulário (`timeout`) |
| `/api/feedback` | `api/feedback.js` | Salva a avaliação da revelação (nota 1-5 + comentário opcional + caminho `form`/`timeout` + localidade país/região/cidade, sem IP) |
| `/api/metrics` | `api/metrics.js` | Devolve contadores, funil e avaliações (exige login do Supabase) |
| `/api/closing` | `api/closing.js` | Data de encerramento da simulação em vigor (só leitura, usada por `/encerrado`) |
| `/api/config` | `api/config.js` | Credenciais públicas do Supabase para o login no cliente |

### Encerramento da simulação (25/11/2026, 23h59min59)

O Hackathon termina em **25/11/2026 às 23h59min59 (horário de Brasília)**. A partir desse momento, sem precisar de deploy:

- `middleware.js` redireciona `/` (no host da simulação) para **`/encerrado`**, uma página que explica que a simulação acabou, sem formulário e sem gravar nada (só lê a data em vigor em `/api/closing`);
- `/api/hit`, `/api/submit`, `/api/event` e `/api/feedback` respondem `410 Gone` e **não gravam mais nada**;
- o painel (`/dashboard`, `/api/metrics`) e o redirecionamento do `admin.` continuam iguais, com os dados coletados até o encerramento.

A página `/encerrado` mostra a data de encerramento em vigor, lida de `/api/closing`.

### Proteção das rotas de escrita

As rotas que gravam (`/api/hit`, `/api/submit`, `/api/event`, `/api/feedback`) passam por `apps/front-end/lib/request-guard.js` antes de tocar o banco: exigem método **POST** (405 caso contrário) e **mesma origem** — o `Origin` (ou, na falta, o `Referer`) precisa bater com o host da requisição, senão respondem `403`. Sem `Origin` nem `Referer` a chamada passa, porque há navegadores e políticas de privacidade que não os enviam. Isso eleva a barra contra chamadas feitas pelo JS de outro site, mas **não** para um atacante que monta a requisição crua (curl/script), que pode omitir ou forjar o `Origin`; a integridade forte dependeria de validar o token do Turnstile no servidor e/ou rate limit. O controle de data (acima) é independente desse guard e continua sendo quem barra tudo após o encerramento.

- **Front-end:** HTML/CSS/JS puro, sem framework e sem build.
- **Back-end:** funções serverless do Vercel (`/api`).
- **Banco de dados:** [Supabase](https://supabase.com) (Postgres). Migrations em `supabase/migrations/`, aplicadas automaticamente pelo CI.

---

## Painel de métricas

- Acesse em **`/dashboard`**.
- Mostra: **Acessos à página** e **Caíram na simulação de phishing** (contadores — é só aqui que entra a regra de negócio: *caiu* = clicou em Confirmar antes de o tempo esgotar, preenchendo ou não; não há card de "não caíram", porque quem só abriu e saiu também não caiu e os acessos não são deduplicados por IP), **Jornada na simulação** (funil em escada: Acessos à página → Chegaram à tela de revelação, com o detalhamento "Por qual caminho" (recolhido; abre pelo botão "?" do degrau) — *Caíram no phishing* (clicaram em Confirmar antes de o cronômetro zerar), subdividido em preencheram ao menos um campo / deixaram todos os campos em branco / preenchimento não medido (cliques antes de 21/11, 12h), e *Não caíram no phishing* (esperaram o cronômetro zerar) → Avaliaram a simulação; cada % é sobre o degrau de cima), **Acertos com os dados do PDF** (frase-resumo de quantos acertaram os 4 campos e, por linha, 4 marcadores de campo certo/errado com o nº de envios — "0 campos certos" inclui quem errou todos ou deixou em branco; a comparação com os valores do PDF é feita no navegador e o banco guarda só o número de acertos de 0 a 4 e quantos campos foram preenchidos, nunca o conteúdo), **Avaliações da simulação** (média, distribuição das notas, quantas vieram de quem **caiu no phishing** × quem **não caiu**, e comentários com o selo do caminho) e **Localização dos acessos** — um card com alternância entre **País / Estado / Cidade** (padrão: Estado), agregado e sem IP.
- **"Caíram na simulação de phishing"** = clique em *"Confirmar e desbloquear acesso"* (deduplicado por IP). Quem confirma cai na isca e vai direto para a revelação; reusa o contador de envios que já tinha histórico.
- **Revelação ao esgotar o tempo:** o cronômetro de urgência é de **5 minutos**. Se ele zera e a pessoa **não** preencheu o formulário, roda uma animação própria ("sessão expirada") e aparece a revelação na versão **"Você não caiu"** — mesma lição, tom diferente. Isso registra o estágio `timeout` no funil e, na avaliação, o campo de comentário vira *"O que te fez desconfiar?"*. Observação: o cronômetro só alcança quem deixa a aba aberta até o fim; quem fecha antes não vê a revelação.
- **Avaliações:** na revelação há um formulário de feedback (nota de 1 a 5 + comentário opcional) sobre a ideia da simulação. É anônimo (sem IP) e fica persistido na tabela `feedback`, junto com o **caminho** (`form` = caiu na isca · `timeout` = não caiu) e a localidade de quem avaliou (país/região/cidade, dos cabeçalhos de geo do Vercel). O painel mostra o selo do caminho e a localidade em cada avaliação.
- **Privacidade:** todo o funil é contagem agregada por etapa, sem IP e sem cookie.
- **Acesso restrito:** o painel exige login; a API `/api/metrics` valida o token do usuário no servidor antes de devolver os dados.

---

## Nota ética

Este projeto foi feito para **conscientização de segurança** dentro de um hackathon: mostrar, sem enganar ninguém de verdade, por que não se deve publicar links apontando para domínios não registrados. Ele não imita nenhuma empresa real, não tem tela de login e não captura dados de usuários. Use apenas com esse propósito.
