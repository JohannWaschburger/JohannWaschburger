---
name: "design-system-figma"
description: "Monta no Figma um design system completo a partir do pacote (zip) que o usuário manda: variáveis com modos, estilos de texto e efeito, componentes com variantes, páginas de documentação (Capa, Fundamentos, Marca e assinaturas, Componentes) e, se pedido, a mini apresentação de identidade visual em slides 1920×1080. Use SEMPRE que o usuário mandar um zip de design system junto com um link do Figma, pedir para 'fazer o mesmo nessa página', 'montar o DS no Figma', 'passar o design system pro Figma', 'fazer a apresentação da identidade', renumerar ou ajustar slides dessa apresentação, ou corrigir algo num DS já montado."
---

# Design system no Figma (do zip ao arquivo pronto)

Objetivo: pegar o pacote de design system (tokens.css/json, componentes.css, design-system-completo.html, assets, md de regras) e reconstruir tudo no Figma como um sistema VIVO: tudo ligado a variáveis, componentes com variantes reais, páginas de documentação que explicam o porquê. O usuário é designer gráfico, trabalha com campanhas de indicadores e eventos de trading (Nelogica, Profit, BlackArrow) e espera acabamento de agência.

Esta skill é viva. Antes de começar, leia `FEEDBACK.md` (regras que vieram de correções do usuário; elas ganham de qualquer coisa escrita aqui). Ao terminar, aplique o protocolo de aprendizado no fim deste arquivo.

## Como o usuário trabalha (ler antes de tudo)
- Não quer aprovar cada passo nem responder perguntas: trabalhe sozinho até o fim e decida pelos padrões desta skill. Só pare se faltar algo impossível de deduzir (ex.: link do Figma).
- Responde em português, curto. Entrega final em português, em lista organizada por "o que foi feito / páginas / pendências".
- Pedidos chegam encadeados ("perfeito, agora faça o mesmo nessa página com esse DS"). "O mesmo" = o fluxo completo desta skill, no padrão do último projeto aprovado.
- Escopo vem por exclusão no meio do trabalho ("não precisa da LP nem da parte de vídeos"): obedecer na hora, apagar o que já foi feito dessa parte (páginas, variáveis, estilos) e não mencionar mais.
- Ele mexe no arquivo entre um pedido e outro (apaga slides, tira um fio). O que ele removeu, NÃO recolocar: perceber, respeitar e avisar em uma linha.
- Nunca mexer nas páginas que já existiam no arquivo (Inspos, Logos, Miv, Fundos, paleta etc.) nem nos estilos que ele já tinha. Só clonar de lá.

## Fluxo (fases, nessa ordem)

### 0. Preparar
1. Extrair o zip num diretório novo do scratchpad (`dsN_in/`). Ler NESSA ordem: `LEIA-PRIMEIRO.md` → `design-system.md` → `tokens.css`/`tokens.json` → `componentes/*.css` → texto do `design-system-completo.html` (extrair para `dsN_doc.txt`: avisos legais, FAQ, passos, regras literais).
2. Carregar a skill `/figma-use` (obrigatória antes de `use_figma`) e criar a sessão (`create_session` com o fileKey). Reusar o sessionId em tudo.
3. Inventariar o arquivo: páginas, estilos e variáveis já existentes, e o que dá para CLONAR (logos vetoriais, fundos, ícones). Clonar é melhor que redesenhar.
4. Checar as fontes: `figma.listAvailableFontsAsync()`. Fonte que não existe → substituta com métrica parecida, ligada à variável de fonte (ex.: Flatory Serif → Gelasio; Clear Sans → Open Sans). Avisar na entrega.
5. Criar o ledger `dsN_state.json` no scratchpad com TODOS os ids (páginas, coleções, modos, componentes). Atualizar a cada fase: o contexto vai ser compactado no meio do trabalho e o ledger é o que salva.
6. Criar tarefas (TaskCreate) por fase.

### 1. Fundação (variáveis, estilos, efeitos)
Arquitetura fixa (detalhes em `references/estrutura-ds.md`):
- **Primitivas** (modo "Valor"): todas as cores cruas da paleta, derivados, estados, alphas.
- **Cor** (semântica, 2–3 modos = as superfícies do DS, ex.: Noite/Superfície/Clara, Papel/Palco azul/Tinta): `color/surface`, `on-surface`, `primary`, `accent`, `border`, `focus`, `success`... todos ALIAS das primitivas. Trocar o modo de um frame tem que recolorir tudo, inclusive logo e assinaturas (`logo/cor`, `arco/aceso`...).
- **Espaço e forma**: `space/1–12` (múltiplos de 8), `radius/*` com nome de função, alturas de botão.
- **Tipografia**: `fonte/titulo`, `fonte/corpo`, `fonte/mono` (STRING) ligadas aos estilos de texto.
- Escopos explícitos em TODA variável (nunca ALL_SCOPES).
- Estilos de texto com nome por papel: `Título/*`, `Corpo/*`, `Botão/*`, `Mono/*` (+ o que o DS tiver).
- Estilos de efeito: elevações, luzes, foco, e as assinaturas que forem sombra.

### 2. Componentes
- Componentes de marca primeiro (página Marca): logos em todas as versões (vetores com fill em `logo/cor` ou nas primitivas), ícone, assinaturas visuais do DS (A1, A2, emendas, fundos).
- Depois UI (página Componentes): Botão (Tipo × Estado × Tamanho, props Texto e Seta), Etiqueta/Rótulo, Card, Passo, Lista, FAQ, Campo (Repouso/Foco/Erro), Formulário de captura, Nav, Barra fixa mobile, Rodapé (texto legal LITERAL do doc), Placeholder de imagem (com a medida escrita).
- Todo componente: auto layout, fills/strokes/raios/espaços ligados a variável, texto em estilo, `description` dizendo quando usar.
- Texto faltando no pacote → `[[FALTA: o que é]]` visível no componente e listado na entrega. Nunca inventar dado institucional, título de live, CNPJ, política de privacidade.
- Armadilhas de API: ver `references/api-figma.md` (leitura obrigatória antes de escrever código).

### 3. Páginas de documentação
Nomear com prefixo quando o arquivo já tem outras páginas (`DS · Capa`, `DS · Fundamentos`, `DS · Marca e assinaturas`, `DS · Componentes`). Conteúdo e layout em `references/estrutura-ds.md`. Tudo em Sections com fundo do DS e legenda explicando USO, não só mostrando.

### 4. Auditoria e verificação (não pular)
- Script de auditoria (em `references/api-figma.md`): variáveis com ALL_SCOPES = 0; fills sólidos sem variável fora de instâncias = 0 (religar por proximidade de hex); nós soltos/instâncias perdidas = 0; páginas antigas intactas.
- Screenshot (`get_screenshot`) de CADA componente e CADA seção. Olhar de verdade: texto cortado, alturas colapsadas, glow cortado, anel de foco invisível, variante com texto errado.
- Degradês ficam em hex (Figma não liga parada de degradê a variável): dizer isso na entrega.

### 5. Entrega
Mensagem em português: link do arquivo, o que existe em cada página, variáveis/modos (como trocar), o que foi clonado do arquivo, fontes substituídas, `[[FALTA]]`, o que ficou de fora e por quê, e oferta do próximo passo natural (ex.: mini apresentação).

## Mini apresentação de identidade (quando pedida)
"Faça o mesmo que a apresentação X para esse DS" → receita em `references/apresentacao.md`. Ler o deck de referência por screenshot antes; copiar a ESTRUTURA (header com seção e "NN / total", rodapé, grade de slides 1920×1080), nunca o visual do outro projeto.
Ajustes posteriores ("tirei o que não precisa, troque os números, veja os títulos") → renumerar todos "NN / total" pela ordem real da grade, revisar header/título de cada slide contra o conteúdo que sobrou, e não recolocar nada que ele tirou.

## Protocolo de aprendizado (como esta skill melhora)
Sempre que o usuário corrigir, reclamar, elogiar algo específico, ou pedir mudança de rota:
1. Registrar em `FEEDBACK.md` uma entrada: data, projeto, o que ele disse (citação curta), a regra geral que sai disso, e onde a regra foi aplicada na skill.
2. Se a regra muda o fluxo, editar a seção certa deste SKILL.md ou do reference (não só o FEEDBACK).
3. Bug de API resolvido com contorno → adicionar em `references/api-figma.md` (sintoma → causa → solução).
4. Projeto novo concluído → uma linha em `references/projetos.md` (fileKey, ids principais, decisões que valem reaproveitar).
5. Ao final, dizer ao usuário em uma linha o que foi aprendido e salvo na skill. Se a skill estiver num repositório, commitar a mudança.
Quando o usuário disser "anota isso na skill", "lembra disso", "da próxima vez...", é feedback: aplicar o protocolo na hora.
