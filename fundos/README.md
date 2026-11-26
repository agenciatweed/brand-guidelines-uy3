# Fundos de rede

Duas imagens de fundo para compor cenas escuras. Elas são **opcionais**: Carbono Profundo liso continua sendo o fundo escuro padrão. Use a rede quando a peça pedir mais profundidade e textura.

← [Voltar ao README principal](../README.md)

> Recurso adicionado em novembro de 2026, depois da edição v1.0 do manual. Ainda não consta do PDF; as regras abaixo valem até a próxima edição.

## Arquivos

| | Arquivo | Formato | Uso indicado |
|---|---|---|---|
| <img src="UY3_fundo_rede_horizontal.jpg" width="240" alt="Fundo de rede horizontal"> | [`UY3_fundo_rede_horizontal.jpg`](UY3_fundo_rede_horizontal.jpg) | 2576 × 1717 px · 3:2 · JPG sRGB | Slides 16:9, banners, capas de vídeo, painéis horizontais, hero de página |
| <img src="UY3_fundo_rede_vertical.jpg" width="120" alt="Fundo de rede vertical"> | [`UY3_fundo_rede_vertical.jpg`](UY3_fundo_rede_vertical.jpg) | 1717 × 2576 px · 2:3 · JPG sRGB | Stories e Reels 9:16, posts 4:5, cartazes, telas de celular |

O fundo médio das imagens fica em torno de **#1A0B02**, entre `Carbono` (#150903) e `Carbono Quente` (#261003). Os nós e as linhas são laranja queimado, com ponto máximo próximo de #DE7839. Tudo fica dentro da escala de carbono do sistema, sem preto neutro.

## Exemplos de aplicação

<p>
  <img src="exemplos/exemplo-slide-16x9.jpg" width="560" alt="Exemplo: capa de slide 16:9 sobre o fundo de rede horizontal">
  <img src="exemplos/exemplo-story-9x16.jpg" width="176" alt="Exemplo: story 9:16 sobre o fundo de rede vertical">
</p>

Nos dois exemplos, o véu de Carbono Profundo deixa o lado do texto quase liso e a rede aparece inteira do outro lado.

## Regras de uso

**Quando usar**
- Somente em composições de fundo escuro: capas e aberturas de apresentação, painéis de evento, fundos de vídeo, posts e stories, hero de landing page.
- No site, as superfícies escuras já seguem o sistema do `DESIGN.md`. A rede serve para peças fora dele.
- Não use atrás de tabelas, gráficos, formulários ou textos longos. Nesses casos, use Carbono liso.

**Enquadramento**
- Escale proporcionalmente para cobrir a área e corte o excedente (`background-size: cover`). Nunca distorça.
- Escolha a versão pela orientação da peça: horizontal para formatos largos, vertical para formatos altos.
- Não recolora, não aplique filtros, desfoque, brilho ou outras cores, e não inverta as cores. A rede é sempre laranja sobre carbono.
- Não combine com a composição degradê nem com fundo Brasa na mesma superfície.

**Texto e logotipo**
- Texto em `Tinta Clara` (#F6ECE6, 16,5:1 sobre o fundo) e `Tinta Clara Suave` (#B09A8D, 7,2:1). Acento de texto em `Brasa Alta` (#FF8C45, 8,3:1).
- Logotipo na versão **principal Brasa** (6,4:1) ou **negativa**, com a área de proteção de 1X.
- Sobre um nó, o contraste cai (Tinta Clara fica em 2,6:1). Posicione texto e logotipo em áreas com menos nós ou aplique um **véu de Carbono Profundo** atrás do bloco de texto, como nos exemplos:
  - horizontal: `linear-gradient(90deg, rgba(12,5,0,.88) 0%, rgba(12,5,0,.72) 38%, rgba(12,5,0,0) 70%)`
  - vertical: `linear-gradient(0deg, rgba(12,5,0,.92) 0%, rgba(12,5,0,.78) 34%, rgba(12,5,0,0) 62%)`
- A rede é textura, não acento. Com ela em cena, use Brasa só onde houver função (ação, estado ativo, caminho), como manda a regra da Brasa escassa.

## Uso na web

```css
.cena-escura {
  background: var(--uy3-carbono) url("fundos/UY3_fundo_rede_horizontal.jpg") center / cover no-repeat;
  color: var(--uy3-tinta-clara);
}
```

A cor de fundo `--uy3-carbono` aparece enquanto a imagem carrega e quando ela falha, sem salto visível.
