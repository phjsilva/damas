# Damas — Estrutura de Dados

Jogo para dois jogadores no mesmo navegador, com uma matriz 8×8 e JavaScript puro.
A lógica fica em `back/damas.js`; os arquivos de `front/` desenham o tabuleiro e
mostram as explicações. Não há bibliotecas de terceiros.

## Executar

Na pasta do projeto:

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

Abra http://127.0.0.1:5500/front/index.html. Para encerrar, pressione Ctrl+C.
A página do código fica em http://127.0.0.1:5500/front/codigo.html.
Também é possível abrir os arquivos HTML diretamente no navegador.
