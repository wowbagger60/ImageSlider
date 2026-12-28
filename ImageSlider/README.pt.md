# Image Slider

[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | Português (Brasil)

Módulo para a visualização em cartões do IP-Symcon, de Ueli Schweizer / Cassanis Automation.
Prefixo: `IMGS`.

O Image Slider mostra objetos de mídia de imagem como galeria em um cartão. Cada
cliente navega, aplica zoom e mostra ou oculta as legendas independentemente dos demais.

## Sumário

1. [Requisitos](#1-requisitos)
2. [Instalação e primeiro teste](#2-instalação-e-primeiro-teste)
3. [Imagens](#3-imagens)
4. [Exibição](#4-exibição)
5. [Uso do cartão](#5-uso-do-cartão)
6. [Funções de script](#6-funções-de-script)
7. [Atualização da versão 2](#7-atualização-da-versão-2)
8. [Apoio](#8-apoio)
9. [Alterações](#9-alterações)

## 1. Requisitos

- IP-Symcon 8.1 ou superior.
- A partir da versão 9.1, o cartão também pode ser exibido em tela cheia. Versões
  anteriores oferecem apenas a exibição em cartão.

## 2. Instalação e primeiro teste

1. Instale a biblioteca pela Module Store ou pelo Module Control e crie uma instância
   do Image Slider.
2. Em “Imagens”, adicione um ou mais objetos de mídia de imagem e aplique.
3. Exiba a instância como cartão na visualização e navegue com as setas ou deslizando.

## 3. Imagens

Cada item da lista é formado por um objeto de mídia de imagem e, opcionalmente, um
título e uma descrição. A ordem pode ser alterada arrastando e soltando.

Cada imagem só pode aparecer uma vez. Um item vazio, um objeto de mídia excluído ou que
não seja uma imagem coloca a instância no estado “Configuração inválida”; a causa
aparece no formulário de configuração. As imagens válidas continuam sendo exibidas.

Objetos de mídia alterados, como imagens de câmera, são atualizados automaticamente no
cartão.

As imagens são carregadas por um WebHook que a própria instância registra. O navegador
as mantém em cache, e a próxima imagem e a anterior são pré-carregadas. O WebHook
fornece somente imagens da própria instância e apenas com o token de acesso dela.

## 4. Exibição

| Configuração | Padrão | Descrição |
|---|---|---|
| Transição | Esmaecer | Esmaecer, deslizar ou sem transição |
| Duração da transição | 300 ms | 0 a 5000 ms |
| Mostrar legendas por padrão | ativado | Estado inicial das legendas ao abrir o cartão |
| Mostrar setas de navegação | ativado | Setas à esquerda e à direita |
| Mostrar contador de imagens | ativado | “1 / 5” no canto inferior direito |
| Mostrar botões de zoom no cartão | ativado | Botões `+` e `−`; nunca aparecem em tela cheia |

## 5. Uso do cartão

- **Navegar:** setas, deslizar para a esquerda ou para a direita, teclas de seta.
  Deslizar na vertical rola a página do Symcon.
- **Zoom:** pinça com dois dedos, botões de zoom, Ctrl+roda do mouse (inclusive pinça no
  trackpad) ou teclas `+`, `-` e `0`. Em tela cheia, a roda do mouse aplica zoom sem Ctrl.
- **Mover:** com a imagem ampliada, use um ou dois dedos ou o mouse. Nesse estado,
  deslizar não troca de imagem; use as setas.
- **Legendas:** o ícone no canto inferior esquerdo mostra e oculta título e descrição.

Posição, zoom e legendas pertencem a cada cliente. A imagem e o zoom são mantidos quando
o cartão é recarregado na mesma aba do navegador.

> **Pinça no aplicativo Symcon:** em páginas com rolagem, o iOS assume os gestos com dois
> dedos no aplicativo Symcon antes que o cartão os receba. Nesse caso, use os botões de
> zoom. A pinça funciona em navegadores e em tela cheia.

## 6. Funções de script

```php
IMGS_AddImage(int $InstanceID, int $MediaID): bool;
IMGS_RemoveImage(int $InstanceID, int $MediaID): bool;
IMGS_ClearImages(int $InstanceID): bool;
IMGS_SetImageText(int $InstanceID, int $MediaID, string $Title, string $Description): bool;
```

| Função | Efeito |
|---|---|
| `IMGS_AddImage` | acrescenta temporariamente uma imagem às imagens configuradas |
| `IMGS_RemoveImage` | remove uma imagem temporária, nunca uma configurada |
| `IMGS_ClearImages` | remove todas as imagens temporárias |
| `IMGS_SetImageText` | altera temporariamente o título e a descrição de uma imagem configurada ou temporária |

As alterações temporárias são perdidas quando o IP-Symcon é reiniciado.

## 7. Atualização da versão 2

A versão 3 oferece apenas uma lista de imagens por instância. Para vários álbuns, crie
várias instâncias. A conversão é feita automaticamente na primeira inicialização após a
atualização:

1. O primeiro álbum, até então o álbum padrão, passa a ser a lista de imagens da
   instância. O cartão mostra as mesmas imagens de antes.
2. Se a instância continha outros álbuns, o formulário de configuração mostra a seção
   “Álbuns da versão 2” e um aviso aparece na janela de mensagens. Os álbuns são
   mantidos até que você decida o que fazer:
   - **Criar como nova instância:** cria, ao lado da instância existente, uma instância
     do Image Slider com o nome do álbum, incluindo imagens, legendas e configurações de
     exibição. Depois, posicione a nova instância na visualização.
   - **Descartar álbuns antigos:** exclui definitivamente os álbuns restantes.

**Adaptar scripts:** as funções não têm mais o parâmetro `$AlbumName`, e
`IMGS_SetAlbum()` foi removida. Scripts que usam essas funções geram um erro após a
atualização e precisam ser adaptados:

| Versão 2 | Versão 3 |
|---|---|
| `IMGS_SetAlbum($id, 'Férias')` | removida; crie uma instância para o álbum e exiba-a |
| `IMGS_AddImage($id, 'Férias', $media)` | `IMGS_AddImage($id, $media)` na instância do álbum |
| `IMGS_RemoveImage($id, 'Férias', $media)` | `IMGS_RemoveImage($id, $media)` |
| `IMGS_ClearImages($id, 'Férias')` | `IMGS_ClearImages($id)` |
| `IMGS_SetImageText($id, 'Férias', $media, $t, $d)` | `IMGS_SetImageText($id, $media, $t, $d)` |

## 8. Apoio

Este módulo é gratuito. Se quiser apoiar o autor, você pode fazer uma doação pelo
PayPal para ueli.schweizer@cassanis.fr

## 9. Alterações

**3.0 Build 19:**

- Formulário de configuração, mensagens e textos do cartão também em francês e português
  do Brasil, conforme o idioma configurado no IP-Symcon.
- Documentação em quatro idiomas.

**3.0 Build 18:**

- Corrigido: a versão mais recente do Symcon recusava a migração automática dos álbuns
  da versão 2.

**3.0:**

- Uma lista de imagens por instância em vez de vários álbuns, com migração automática
  (consulte [Atualização da versão 2](#7-atualização-da-versão-2)).
- Cada cliente navega de forma independente; antes, a imagem mudava em todos os clientes.
- As imagens são carregadas por um WebHook, mantidas em cache e pré-carregadas. Isso
  torna o acesso via Connect e VPN bem mais rápido.
- Objetos de mídia alterados ou excluídos são considerados imediatamente.
- Zoom com pinça, botões de zoom, Ctrl+roda do mouse e teclado; movimentação com um ou
  dois dedos. A página do Symcon continua rolando ao deslizar na vertical.
- Opções para setas de navegação, contador de imagens e botões de zoom.
- Exibição em tela cheia a partir do IP-Symcon 9.1.
- Imagens que não podem ser exibidas não bloqueiam mais a navegação.
- Nas transições, a imagem anterior não aparece mais através de imagens transparentes.
- As funções de script não têm mais nome de álbum; `IMGS_SetAlbum()` foi removida.

**2.1:**

- Troca de imagens com gestos de deslizar em dispositivos de toque.
- Legendas podem ser mostradas e ocultadas pelo ícone na parte inferior do cartão.
- Estado inicial das legendas configurável.
