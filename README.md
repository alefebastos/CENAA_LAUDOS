# Análise de Outliers & Validação Agronômica

Site estático de página única (`index.html`). Não tem backend, não tem build, não guarda nada em servidor — toda a leitura dos `.xlsx` e o processamento acontecem no navegador de quem estiver usando. A única dependência externa é a biblioteca `xlsx-js-style`, carregada via CDN (jsdelivr) dentro do próprio `index.html`.

## Deploy na Vercel

Qualquer uma das três opções abaixo funciona — escolha a que for mais prática.

### Opção 1 — Arrastar e soltar (sem instalar nada)
1. Acesse [vercel.com/new](https://vercel.com/new) e faça login.
2. Arraste esta pasta inteira (ou um `.zip` dela) para a área de upload.
3. Clique em **Deploy**. Pronto — a Vercel detecta automaticamente que é um site estático.

### Opção 2 — Vercel CLI
```bash
npm i -g vercel
cd pasta-do-projeto
vercel --prod
```
Siga as perguntas no terminal (nome do projeto, etc.). Em ~30 segundos o link de produção aparece.

### Opção 3 — GitHub + Vercel (com deploy automático a cada push)
1. Crie um repositório no GitHub e suba estes arquivos:
   ```bash
   git init
   git add .
   git commit -m "Análise de outliers - laudos de solo"
   git branch -M main
   git remote add origin <url-do-seu-repositorio>
   git push -u origin main
   ```
2. Em [vercel.com/new](https://vercel.com/new), clique em **Import Git Repository** e selecione o repositório.
3. Não é preciso configurar nada (sem framework, sem build command) — clique em **Deploy**.
4. A partir daí, todo `git push` na branch principal atualiza o site automaticamente.

## Estrutura

```
index.html     → a aplicação inteira (upload, análise, tabelas, export Excel)
vercel.json    → configuração mínima (URLs limpas)
README.md      → este arquivo
```

## Observações

- **Privacidade:** os arquivos `.xlsx` enviados pelos usuários nunca saem do navegador deles — nada é enviado a nenhum servidor, nem mesmo à Vercel. A Vercel só hospeda os arquivos estáticos (HTML/JS/CSS).
- **Domínio:** a Vercel gera automaticamente uma URL do tipo `nome-do-projeto.vercel.app`. Um domínio próprio pode ser adicionado depois em Project → Settings → Domains.
- **Internet necessária:** mesmo hospedado, o site precisa que o navegador de quem usa tenha acesso à internet na primeira carga, para baixar a biblioteca de leitura/escrita de Excel (`cdn.jsdelivr.net`).
