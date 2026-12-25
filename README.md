# Captura de Pilha — GitHub Pages

Pagina de captura offline: camera ao vivo, fotos andando em volta da pilha,
gera pacote .zip (fotos + manifest.json) para processar no PC com stockpile_pc.py.

## Publicar no GitHub Pages
1. Crie um repositorio publico no GitHub (ex.: captura-pilha).
2. Envie estes arquivos para a raiz do repositorio:
   index.html, sw.js, manifest.webmanifest
3. No repositorio: Settings > Pages > Branch: main, pasta: / (root) > Save.
4. Aguarde 1-2 minutos. URL: https://SEU-USUARIO.github.io/captura-pilha/
5. Abra a URL no celular e permita a camera.
6. Opcional: menu do navegador > Adicionar a tela inicial.
   Depois da primeira visita, a pagina abre offline (service worker).

## Uso no campo
- Referencia de escala de 1 m no chao, encostada na pilha.
- Volta completa devagar, 1,5 a 3 m, 30-60 fotos.
- Gerar pacote .zip e levar para o PC.
- No PC: python stockpile_pc.py pacote.zip --reference-m 1.0 --reference-units XX
