# core-blog-api · API de blog compartilhada

No ambiente do Lab, siga também o `AGENTS.md` da raiz do ArtificialisLab.

## Ficha
- **Destino:** vps (imagem)
- **GitHub:** `artificialislab/core-blog-api`
- **No ar em:** três sites de clientes
- **Página no Obsidian:** sem página própria indicada

## Arquitetura

A API usa Node.js, Express e PostgreSQL. Os sites consomem o mesmo contrato de posts, autenticação e capas. Mudanças na API exigem decisão do André porque podem afetar os três sites. Mantenha as migrações aditivas. Para alterar ou apagar dados, obtenha autorização específica.

## Comandos

- **Preparar e testar:** Node 22.12 ou superior. Rode `npm ci` e `npm test`.
- **Integrar:** confira a versão testada e as verificações obrigatórias da PR. O repositório é público. Mantenha fora dele dados, endereços internos e credenciais.
- **Publicar:** o fluxo `.github/workflows/docker-publish.yml` é manual. A integração na `main` não publica a imagem nem atualiza os sites.
- **Conferir no destino:** para documentação, confira a versão integrada. Para uma nova imagem, confira a versão em uso e abra a listagem e um artigo em cada site. Publicar artigos é uma operação separada.
