# Censura 18

Página estática da campanha **Sugestões de Presentes** da Censura 18.

## Conteúdo

- `index.html` — página inicial da campanha, com 27 páginas.
- `Encerramento do site C18.html` — cópia idêntica da página inicial. O nome é mantido para preservar a URL já divulgada.
- `assets/sugestoes-de-presentes/page-01.jpg` … `page-27.jpg` — páginas da campanha, extraídas diretamente do PDF original, na resolução de 1767 × 2500 pixels e sem recompressão.
- `assets/black-friday/` — imagens da campanha anterior, mantidas para preservar os caminhos antigos.
- `CNAME` — domínio próprio `censura18.com.br`.

## Características

- **Sem build:** HTML e imagens são servidos diretamente pelo GitHub Pages, sem CDN ou fontes externas.
- **Responsiva:** abaixo de 560 px de largura cada página ocupa a largura da tela.
- **Link na última página:** o botão e a linha com a URL na arte levam a `https://censura18.my.canva.site/c18`. Um anel discreto indica o botão, sem duplicar o texto da imagem. O link também possui rótulo acessível e indicação de foco pelo teclado.
- **Carregamento leve:** a capa tem prioridade de carregamento; as demais imagens usam `loading="lazy"`. As dimensões informadas no HTML reservam o espaço de cada página antes do carregamento.

## Publicação

O domínio **https://censura18.com.br/** é publicado a partir da raiz da branch `main` deste repositório, **`Censura18/Censura18`**, pelo GitHub Pages. Alterações em outras branches só chegam ao site depois de integradas à `main`; faça isso por pull request.

A cópia em **https://lucienealves63.github.io/Censura-18/** é mantida em outro repositório e não é atualizada automaticamente pelas alterações aqui. Para atualizá-la também, um responsável com acesso ao outro repositório precisa replicar as duas páginas HTML e os novos arquivos de `assets/` e seguir o fluxo de publicação daquele repositório.

## Como atualizar a campanha

1. Extraia ou converta as páginas do novo PDF para JPEG, preservando a proporção e a qualidade da arte. Se o PDF já contiver imagens JPEG que ocupam as páginas inteiras, prefira extraí-las sem recompressão.
2. Crie uma pasta para a campanha em `assets/` e atualize as referências, dimensões, textos alternativos, título e descrição em `index.html` e `Encerramento do site C18.html`. Os dois arquivos devem continuar idênticos.
3. Se a arte final mudar, meça novamente o botão e a URL para ajustar a área clicável (`.cta-link`) e o anel (`.cta-ring`). Confira o link em telas grandes e pequenas e também com o teclado.
4. Atualize este README e abra um pull request para a `main`. Se necessário, peça ao responsável pela cópia no outro repositório que sincronize a campanha.
