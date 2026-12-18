# Passeio 3D do estoque

Passeio virtual pelos dois ambientes do estoque de telecom, já com o layout novo.

- Tour guiado com 8 paradas: Anterior, Tocar/Pausar e Próximo (ou as setas do teclado)
- Etiquetas com linha-guia em cada mudança, e o botão "Mostrar todas as etiquetas"
- Modo livre: arraste para girar, role para zoom, botão direito para mover, W A S D para andar
- Atalhos para Ambiente 1, Ambiente 2 e Visão aérea

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | a página (Three.js, carregado do jsDelivr) |
| `estoque.glb` | o modelo 3D exportado do Blender |
| `piso_ambiente1.jpg`, `piso_ambiente2.jpg`, `laje_isopor.jpg` | texturas do piso e do teto |

## Publicar no GitHub Pages

1. Suba todos os arquivos desta pasta para a raiz de um repositório (ou para uma pasta dele).
2. No repositório, abra Settings > Pages, escolha "Deploy from a branch", o branch `main` e a pasta `/ (root)`.
3. Depois de 1 ou 2 minutos, o passeio fica em `https://<seu-usuario>.github.io/<repositorio>/`.

Abrir o `index.html` com dois cliques não carrega o modelo, porque o navegador bloqueia a leitura de arquivos locais. Para testar no computador, rode um servidor na pasta:

```
python -m http.server 8000
```

e abra `http://localhost:8000`.
