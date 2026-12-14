# SURF LOG

Dashboard pessoal de atividades aquáticas. V1 em HTML/CSS/JavaScript puro, sem dependências, build ou serviços pagos.

## Fonte de dados
- Google Sheets: aba `Sessões` (única fonte de verdade).
- A aplicação consulta a exportação CSV da aba ao abrir a página.
- A planilha deve estar compartilhada como **Qualquer pessoa com o link — Leitor**.
- Para mudar a planilha, atualize a constante `CSV` em `index.html`.

## Publicação gratuita no Cloudflare Pages
1. Entre no painel Cloudflare e abra **Workers & Pages**.
2. Escolha **Create application → Pages → Connect to Git**.
3. Autorize o GitHub e selecione `joaomarcos83/surf-log`.
4. Configure:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: deixar vazio
   - Build output directory: `/`
5. Clique em **Save and Deploy**.

O projeto não precisa de Node, build command, banco de dados, chave secreta ou serviço pago. Cada commit na branch `main` dispara uma nova publicação.

## Escopo V1
- Visão geral com sessões, duração, ondas e modalidades.
- Filtros por ano e modalidade.
- Evolução anual, locais/picos e equipamentos.
- Histórico pesquisável.
- Layout responsivo para celular e desktop.

## Notas de qualidade dos dados
- Os nomes dos locais são preservados conforme a planilha; não agrupamos picos automaticamente.
- Campos sem valor não são tratados como zero.
- Unidades e significado de campos ainda não confirmados (por exemplo, `Surfe`, `Deslocamento` e `Água`) não são usados em cálculos.
- A coluna sem título com estrelas não é interpretada como favorito sem confirmação.
