# Figma Plugin API (use_figma): armadilhas e trechos que funcionaram

Formato: sintoma → causa → solução. Acrescentar aqui todo contorno novo.

## Regras básicas
- Carregar fontes antes de criar/editar texto: `for (const s of styles) await figma.loadFontAsync(s.fontName)`.
- Cores em 0–1. Helper: `const hex=(h,a=1)=>({r:parseInt(h.slice(1,3),16)/255,g:parseInt(h.slice(3,5),16)/255,b:parseInt(h.slice(5,7),16)/255,a})`.
- `await figma.setCurrentPageAsync(page)` antes de mexer numa página; `findAll` só enxerga a página carregada.
- `layoutSizingHorizontal='FILL'` só DEPOIS de `appendChild` num pai com auto layout.
- `figma.createImage(bytes)` funciona; `createImageAsync` não. `clientStorage` não funciona; `sharedPluginData` persiste entre chamadas.
- `setFileThumbnailNodeAsync` não é suportado: não tentar.
- Scripts longos (>8–10 mil caracteres) ficam frágeis: dividir por seção/componente e devolver os ids criados no `return`.

## Variáveis
- Ligar cor: `figma.variables.setBoundVariableForPaint(paint,'color',variable)` DEVOLVE um paint novo. **Ele zera a opacidade do paint.** Reaplicar: `p.opacity=o` depois, ou `fills.map(p=>({...bound, opacity:p.opacity}))`.
- Helper padrão:
  ```js
  const vs=await figma.variables.getLocalVariablesAsync(); const V=n=>vs.find(v=>v.name===n);
  const P=(n,o)=>{const p=figma.variables.setBoundVariableForPaint({type:'SOLID',color:{r:1,g:1,b:1}},'color',V(n)); if(o!=null)p.opacity=o; return p;};
  const bindR=(n,v)=>{for(const c of ['topLeftRadius','topRightRadius','bottomLeftRadius','bottomRightRadius']) n.setBoundVariable(c,V(v));};
  ```
- Nome repetido em coleções diferentes (ex.: `fita/cor` em Primitivas e Cor) → filtrar também por `variableCollectionId`.
- Modo explícito num frame: `frame.setExplicitVariableModeForCollection(colecao, modeId)` (é assim que se mostra a mesma peça em Noite/Clara).
- Fonte em estilo de texto: `textStyle.setBoundVariable('fontFamily', V('fonte/titulo'))`.
- Escopos: cor de superfície `['FRAME_FILL','SHAPE_FILL']`, texto `['TEXT_FILL']`, borda `['STROKE_COLOR']`, primitivas `['ALL_FILLS','STROKE_COLOR','EFFECT_COLOR']`, espaço `['GAP','WIDTH_HEIGHT']`, raio `['CORNER_RADIUS']`, fonte `['FONT_FAMILY']`.
- Paradas de degradê não ligam em variável: deixar em hex e avisar.

## Auto layout e tamanho
- `resize()` trava os sizing modes em FIXED → altura colapsa ou não cresce. Depois do resize, reatribuir `primaryAxisSizingMode`/`counterAxisSizingMode='AUTO'` (ou o que precisar).
- Frames cortam o conteúdo por padrão → `clipsContent=false` para badges, glows e anel de foco.
- Chips/amostras pequenas que colapsam numa tabela → os dois sizing modes FIXED + resize explícito (ex.: 64×40).
- Linhas de lista que somem → altura AUTO na linha.

## Componentes e variantes
- `figma.combineAsVariants(componentes, pai)` e depois organizar a grade das variantes à mão (x/y) e dar padding/fundo ao set.
- **Propriedade TEXT compartilhada no set sobrescreve o texto de cada variante** (Passo 1/2/3 viram iguais). Solução: `set.deleteComponentProperty(id)` e restaurar o texto de cada variante; deixar o texto como override na instância.
- Propriedade: `comp.addComponentProperty('Texto','TEXT','Começar')` + `textNode.componentPropertyReferences={characters:key}`. BOOLEAN para ícone opcional (Seta) via `{visible:key}`.
- Glow/brilho dentro de card (estado Vivo) cortado → posicionar o elemento dentro da área (ex.: y = altura − 90) ou `clipsContent=false`.
- **Anel de foco**: sombra com spread e stroke externo NÃO aparecem (e stroke da cor de foco some em botão da mesma cor). Funciona: retângulo "Anel de foco" absoluto dentro da variante (`layoutPositioning='ABSOLUTE'`), inset −6, stroke 3px `color/focus`, raio = raio do botão + 6, variante com `clipsContent=false`.
- SVG → componente: `figma.createNodeFromSvg(svg)`, mover os filhos para `figma.createComponent()`, apagar o frame, ligar fills a variáveis, `constraints={horizontal:'SCALE',vertical:'SCALE'}`, `rescale`.
- Emendas/vetores de borda (rasgo, montanhas) com fresta → alinhar o vetor rente à borda do componente (`m.y = h - m.height`).
- Script de inspeção pode criar instâncias soltas sem querer → no fim, procurar instâncias órfãs pelo `mainComponent` e remover.

## Organização
- Seções: `figma.createSection()` + `section.resizeWithoutConstraints(w,h)`; fundo da seção com a cor do palco do DS.
- Achatar: `figma.flatten([nós])`.
- Estilos antigos do arquivo (ex.: `tipo/*`, `manual/*`) aparecem em `getLocalTextStylesAsync` → filtrar pelos nossos: `/^(Título|Corpo|Botão|Mono)\//`.

## Transferir imagem/SVG grande
- Upload via mcp.figma.com é bloqueado pela política do proxy: NÃO contornar.
- SVG/base64 grande: mandar em pedaços com checksum por pedaço, RLE `{padrão*n}` para trechos repetidos, reenviar só os pedaços ruins, conferir checksum total. Montar no Figma via `sharedPluginData`.

## Auditoria (rodar no fim)
```js
const vs=await figma.variables.getLocalVariablesAsync();
const allScopes=vs.filter(v=>v.scopes.includes('ALL_SCOPES')).map(v=>v.name);
let unbound=[];
for (const pid of PAGINAS_DS){const p=await figma.getNodeByIdAsync(pid); await figma.setCurrentPageAsync(p);
 p.findAll(n=>'fills' in n&&Array.isArray(n.fills)).forEach(n=>{ if(n.type==='INSTANCE'||n.parent?.type==='INSTANCE') return;
  n.fills.forEach(f=>{if(f.type==='SOLID'&&!f.boundVariables?.color) unbound.push(n.id+' '+n.name);});});}
return {allScopes,unbound};
```
Religar sólidos soltos por proximidade de hex (tolerância .02 por canal) com `setBoundVariableForPaint`, preservando a opacidade.
