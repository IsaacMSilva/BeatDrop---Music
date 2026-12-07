# 🎧 BeatDrop — Music

![CI](https://github.com/IsaacMSilva/BeatDrop---Music/actions/workflows/ci.yml/badge.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

Player de música web inspirado em serviços de streaming, feito com **HTML, CSS e JavaScript puros**: sem frameworks, sem bibliotecas e sem etapa de build.

**Demo:** https://beatdropmusic.netlify.app

> Projeto de estudo de Isaac Mangelli Silva ([@IsaacMSilva](https://github.com/IsaacMSilva)). Não tem vínculo com nenhum serviço de streaming.

## Funcionalidades

**Player**
- Play/pause, próxima e anterior (volta ao início da faixa se já passou de 3 s)
- Aleatório e repetição (desligado, tudo, uma)
- Barra de progresso com seek, volume e mudo
- Teclas de mídia do sistema via [Media Session API](https://developer.mozilla.org/docs/Web/API/Media_Session_API)

**Descoberta**
- Busca em tempo real por música, artista ou álbum (iTunes Search API)
- Navegação por gêneros (Pop, Funk, Sertanejo, MPB, Jazz…)
- Tela de álbum com todas as faixas

**Biblioteca**
- Curtir músicas e lista "Músicas Curtidas"
- Criar, renomear (clique no título) e excluir playlists
- Menu `⋯` em cada faixa: adicionar à fila, tocar em seguida, adicionar ou remover de playlist
- Fila de reprodução em painel lateral
- Adicionar arquivos de áudio do seu computador

**Extras**
- 12 faixas de demonstração sintetizadas no próprio navegador
- Layout responsivo (no celular a barra lateral vira abas)
- Playlists e curtidas salvas em `localStorage`

## Atalhos

| Tecla | Ação |
|---|---|
| `Espaço` | Tocar / pausar |
| `←` / `→` | Voltar / avançar 5 segundos |
| `Shift` + `←` / `→` | Faixa anterior / próxima |

## Como rodar

Não há dependências. Clone o repositório e sirva a pasta com qualquer servidor estático:

```bash
git clone https://github.com/IsaacMSilva/BeatDrop---Music.git
cd BeatDrop---Music
python -m http.server 8000   # abra http://localhost:8000
```

Abrir o `index.html` direto (`file://`) também funciona, mas a busca online exige uma origem `http(s)`.

## Estrutura

```
BeatDrop---Music/
├── index.html   # estrutura da página
├── style.css    # tema escuro, grid e responsividade
└── scripts.js   # player, busca, playlists, fila e sintetizador
```

## Como funciona

- **Busca:** `fetch` na [iTunes Search API](https://performance-partners.apple.com/search-api), que é gratuita, não exige chave e responde com CORS liberado. As faixas encontradas tocam a prévia de 30 segundos fornecida pela API. Cada requisição tem tempo limite de 12 s (`AbortController`).
- **Segurança:** todo texto vindo da API é escapado antes de entrar no HTML, e só URLs `https:` são aceitas para capas e áudio.
- **Faixas de demonstração:** geradas por um pequeno sintetizador (ondas, baixo, bumbo e chimbal), convertidas em WAV e tocadas por um elemento `<audio>`.
- **Estado:** fila, aleatório e repetição ficam em memória; curtidas e playlists ficam no `localStorage`.
- **Arquivos locais:** usam `URL.createObjectURL` e não persistem depois que a página é fechada.

## Limitações

- As músicas da busca tocam só 30 segundos: músicas completas são licenciadas e nenhuma API gratuita as libera.
- Sem contas, login ou sincronização entre dispositivos.

## Personalização

- **Seus próprios MP3:** em `scripts.js`, adicione `src` às faixas do array de demonstração (ex.: `src: 'audio/minha-musica.mp3'`). Com `src`, o sintetizador não é usado.
- **Cor de destaque:** altere `--g` no início de `style.css`.
- **País da busca:** troque `country=BR` nas URLs da iTunes API em `scripts.js`.

## Próximos passos

- Separar `scripts.js` em módulos ES e adicionar testes unitários
- Reordenar músicas arrastando
- Transformar em PWA instalável
- Tela de artista

## Licença

Código sob licença [MIT](LICENSE). Capas e prévias de áudio pertencem aos respectivos artistas e gravadoras e são fornecidas pela iTunes Search API.
