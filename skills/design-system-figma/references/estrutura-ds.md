# Estrutura padrão do DS no Figma

Padrão aprovado em Profit Summit, SMC Advanced e Radar de Abertura. Adaptar nomes ao vocabulário do DS (ex.: "palco", "papel", "noite"), manter a lógica.

## Coleções de variáveis
| Coleção | Modos | Conteúdo |
|---|---|---|
| Primitivas | Valor | `marca/*` ou prefixo do projeto (`ra/*`), `derivado/*` (hover/ativo), `estado/sucesso\|aviso\|perigo`, `neutro/50–950` se houver, `alpha/*` (cor + opacidade no nome: `alpha/luz-14`), `elevacao/tinta` |
| Cor | as superfícies do DS (2–3) | `color/surface`, `surface-alt`, `on-surface`, `titulo`, `muted`, `primary`, `primary-hover/active`, `on-primary`, `accent`, `on-accent`, `border`, `border-strong`, `focus`, `success`, `warning`, `danger`; + tokens de marca que mudam com o fundo (`logo/cor`, `arco/aceso`, `etiqueta/fundo`, `fita/cor`) |
| Espaço e forma | Valor | `space/1–12` (8→96), `radius/*` por função (rotular, agir, conter, pill), `botao/altura`, `altura-sm`, `pad-x`; medidas de assinatura (`pixel/tamanho`) |
| Tipografia | Valor | `fonte/titulo`, `fonte/corpo`, `fonte/mono` |

Regra de cor que veio dos DSs: respeitar os "nunca" do pacote (ex.: vermelho SMC é forma, nunca texto; par proibido de contraste do Radar) e mostrá-los na doc.

## Estilos
- Texto: `Título/Hero, Display, H1–H4` (+ Itálico/Manifesto/Número se o DS tiver), `Corpo/Lead, Base, Base Medium/Bold, Pequeno, Mini`, `Botão/Padrão, Pequeno/Grande`, `Mono/Rótulo, Dado` (caixa alta e tracking quando o DS pedir). fontFamily ligada à variável.
- Efeito: `Elevação/1–4`, luzes e assinaturas do DS (`Botão/Luz`, `Botão/Luz acesa`, `Papel colado`, `Fita`, `Campo/Foco`, `Painel/Luz no topo`).

## Páginas
### DS · Capa
Um frame 1920×1080 (ou o KV do DS) montado com as próprias peças: fundo de marca (instância), logo lockup, etiqueta "Design system · vX · data", título grande, subtítulo, índice das páginas, nota de autoria/fontes. Texto nunca cruzando arco/horizonte.

### DS · Fundamentos
Seções, cada uma com legenda de uso:
1. Cor: primitivas em amostras ligadas + tabela semântica por modo.
2. Superfícies: o mesmo bloco repetido em cada modo (`setExplicitVariableModeForCollection`).
3. Degradês (hex, com nota).
4. Contraste: pares medidos com razão e AA/AAA, incluindo o par proibido marcado.
5. Tipografia: amostra de cada estilo com nome, tamanho/entrelinha, e nota de fonte substituída.
6. Espaço: barras `space/1–12` com legenda "múltiplos de 8 px (space/1 = 8 até space/12 = 96)".
7. Forma e luz: raios por função, sombras/luzes.
8. Motion (se o DS tiver): curvas e durações em texto/diagrama.

### DS · Marca e assinaturas
- Logo: um quadro por versão sobre o fundo CERTO (positivo no claro, negativo no palco, mono em cada fundo), + regras de uso (área de respiro, mínimo, não fazer).
- Uma seção por assinatura visual (A1, A2, emendas, fundo-herói), com exemplo aplicado e versão no claro.
- Seção "Componentes de marca": frame holder com os componentes mestres.

### DS · Componentes
Uma seção por componente (14 no Radar), fundo do palco, título + legenda de uso + o set de variantes + exemplo em contexto quando ajuda.

## O que nunca entra (salvo pedido)
- Gráfico/print do produto (placeholder com medida).
- LP inteira e parte de vídeo, quando o usuário disser que não precisa.
- Dados que o pacote marca como faltando: `[[FALTA: ...]]`.
