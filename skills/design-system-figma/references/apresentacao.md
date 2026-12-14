# Mini apresentação de identidade visual (deck no Figma)

Referência original: deck "Os 4 tempos do mercado" (arquivo `ghilQjlMPNETRzmfL3YaC8`, nó 121-199). Primeira versão feita para o SMC (página "Manual - Apresentação", 34:112).

## Antes de montar
- Abrir o deck de referência por `get_screenshot`/`get_metadata` e copiar a ESTRUTURA: ordem de assuntos, header, rodapé, ritmo de slide cheio x slide de lista. Visual (cores, fonte, assinaturas) vem SEMPRE do DS atual.
- Página nova no arquivo do DS (ex.: "Manual - Apresentação"). Se o arquivo já tem um manual (ex.: página Miv do Radar), não mexer nele; perguntar só se for ambíguo qual dos dois o usuário quer.

## Formato
- Slides: frames 1920×1080, nome "NN · Assunto".
- Grade na página: `x=(i%4)*2080`, `y=floor(i/4)*1240` (4 por linha, 160 px de calha).
- Componente **Header**: props TEXT `Seção` (ex.: "componentes · Botão, Rótulo, Etiqueta, Lista +") e `Página` ("NN / total"). Componente **Rodapé** (marca + nome do projeto). Os dois mestres ficam ABAIXO da grade.
- Tudo usando instâncias dos componentes do DS e estilos/variáveis; nada desenhado solto.

## Sequência que funcionou (11 slides após corte do usuário)
1. Capa · 2. Logo · 3. Cores da marca · 4. Papéis, neutros e estados · 5. Superfícies · 6. Tipografia · 7–8. Assinaturas (A1, A2) · 9. Emendas/elementos de transição · 10. Botão e marcadores · 11. Cards de passo (componentes escalados 1.5× para leitura em slide).
Versão completa começou com 14; o usuário cortou o que não precisava.

## Renumerar / revisar títulos
1. Ler os frames da página, ordenar pela grade (y, depois x).
2. Reposicionar na grade sem buracos; renomear frames "NN · Assunto".
3. Atualizar `Página` = "NN / total" em todas as instâncias do header.
4. Conferir `Seção` e o título de cada slide contra o conteúdo que sobrou (slide que ficou só com 2 componentes não pode ter header listando 4).
5. Não recolocar elemento que o usuário removeu (ex.: fio azul do header) — avisar em uma linha.
6. Screenshot de todos os slides no fim.
