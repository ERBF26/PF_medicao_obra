# Plataforma Medição Física da Obra — Netlify estático

Este repositório foi preparado para publicação sem build e sem pasta `assets`.

## Estrutura obrigatória na raiz

- `.nojekyll`
- `README.md`
- `index.html`
- `netlify.toml`

O `index.html` contém internamente CSS, JavaScript, logos e o modelo Excel. Não adicione uma pasta `dist` e não configure comando de build.

## GitHub → Netlify

1. Envie estes quatro arquivos diretamente para a raiz do repositório.
2. No Netlify, escolha **Import an existing project** e conecte o repositório.
3. Mantenha **Base directory** vazio.
4. Mantenha **Build command** vazio.
5. Use **Publish directory** como `.`.
6. Faça o deploy.

## Corrigir cache de uma publicação anterior

No Netlify, acesse **Deploys → Trigger deploy → Clear cache and deploy site**.

## Acesso local de teste

Use um e-mail corporativo como `planejamento@cury.net`.
