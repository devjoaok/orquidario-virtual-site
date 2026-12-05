# orquidariovirtual.com.br: página de encerramento

Página estática servida pelo GitHub Pages no lugar da plataforma.

- `index.html`: aviso de encerramento e o que aconteceu com os dados.
- `404.html`: qualquer link antigo cai aqui. Links de etiqueta (`/plantas/{id}/...`, o destino do QR code)
  mostram o código impresso na etiqueta (ex.: `P000042`).
- `CNAME`: domínio personalizado do GitHub Pages.

## Publicação
1. GitHub → New repository (público) → enviar estes arquivos para a branch `main`.
2. Settings → Pages → Source: "Deploy from a branch", `main` / `(root)`.
   Custom domain: `orquidariovirtual.com.br`.

## DNS (Registro.br → orquidariovirtual.com.br → DNS → Alterar servidores DNS → "Utilizar os servidores DNS do Registro.br")
| Tipo  | Nome | Valor |
|-------|------|-------|
| A     | (vazio) | 185.199.108.153 |
| A     | (vazio) | 185.199.109.153 |
| A     | (vazio) | 185.199.110.153 |
| A     | (vazio) | 185.199.111.153 |
| CNAME | www  | devjoaok.github.io. |

Depois que o DNS propagar, marcar "Enforce HTTPS" em Settings → Pages. O certificado é emitido pelo GitHub.
