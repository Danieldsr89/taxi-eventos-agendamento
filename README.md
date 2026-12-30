# Nexus Táxi

Site institucional para serviço de táxi e transporte executivo em São Paulo, voltado para eventos, shows, traslados de aeroportos e viagens para o interior, com solicitação de orçamento online.

## Tecnologias utilizadas

- **HTML5** semântico
- **CSS3** (variáveis em `:root`, Flexbox, tipografia fluida com `clamp()`, transições e animação 3D)
- **Google Fonts** (`Plus Jakarta Sans` e `Inter`)

## Estrutura do projeto

```text
.
├── index.html
├── css/
│   ├── style.css   # Estilos globais (reset, variáveis, tipografia, header e botões)
│   └── home.css    # Estilos específicos da página inicial e hero
└── img/            # Imagens, logo e ícones
```

## Status do projeto

- [x] Cabeçalho fixo (`sticky`), navegação com efeito no hover e giro 3D no ícone
- [x] Página inicial (`hero` com chamada principal e botão `Solicitar orçamento`)
- [ ] Página de serviços (`servicos.html`)
- [ ] Página de orçamento (`orcamento.html`)
- [ ] Página sobre (`sobre.html`)
- [ ] Página de contato (`contato.html`)

## Como visualizar localmente

1. Clone o repositório:
   ```bash
   git clone URL_DO_SEU_REPOSITORIO
   ```
2. Abra o arquivo `index.html` no navegador ou use a extensão **Live Server** no VS Code.
