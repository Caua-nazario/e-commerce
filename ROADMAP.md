# E-commerce — Roadmap

> MVP acadêmico de e-commerce — Análise e Desenvolvimento de Sistemas (ADS), UNIFESO.
> Este documento descreve o que já foi entregue e o que está previsto. Nada aqui é promessa de prazo: o que está marcado como **planejado** ainda não foi feito.

## O que é o projeto

Loja virtual desenvolvida como trabalho de MVP da faculdade. O objetivo é construir, ao longo do curso, um e-commerce funcional: primeiro a interface (front-end) e depois a parte de servidor e dados (back-end).

- **Status atual:** MVP de front-end entregue (2º período)
- **Resultado:** nota máxima na primeira avaliação
- **Próxima etapa:** MVP de back-end (4º período) — planejado
- **Tecnologias do front-end entregue:** HTML, CSS e JavaScript
- **Repositório:** https://github.com/Caua-nazario/e-commerce

## Entregue — MVP de front-end (2º período) ✅

Telas e funcionalidades presentes no repositório, na pasta `documento/`:

- `index.html` — página inicial / vitrine
- Produtos — listagem de produtos
- `cart.html` — carrinho
- `favorite.html` — favoritos
- Tela de login e cadastro de usuário
- `account.html` — conta do usuário
- `dashboard.html` — painel
- `navbar.html` — navegação
- Rastreio de pedido
- `assets/` — imagens e recursos das telas

> Observação: na raiz do repositório há também um arquivo `NEW ECOMMERCE.zip` (16,2 MB). A confirmar se o conteúdo dele é o mesmo das telas em `documento/` ou uma versão separada.

## Planejado — MVP de back-end (4º período) 🔜

Etapa prevista para o 4º período do curso. **Nada abaixo foi feito ainda — é plano, não entrega.**

- Back-end do e-commerce — escopo a confirmar
- APIs, banco de dados e autenticação — a confirmar
- Integração do back-end com as telas de front-end já entregues — a confirmar

## Time

Projeto em equipe, da turma de ADS da UNIFESO:

- Cauã Nazário Xavier
- Igor Souza
- Yan
- João Pedro
- Fabio
- Luan

Os seis acima formam o time do projeto. O time se dividiu nas tarefas e nem todos atuaram em código: no histórico de commits do repositório, os autores de código visíveis são Cauã, Igor Souza e Yan (usuário `ynzmd`). As contribuições específicas de cada um — quem programou cada tela ou funcionalidade — não estão detalhadas aqui; a confirmar com o time.

**Professor avaliador e orientador:** Rodrigo Braga — avaliou a apresentação do trabalho e orientou o time, sempre disponível quando o time precisou. Ele não é membro do time nem contribuidor de código do projeto.

## Como rodar o front-end atual

O front-end entregue é estático (HTML, CSS e JavaScript), sem etapa de build visível no repositório.

1. Clone o repositório ou baixe os arquivos.
2. Abra a pasta do projeto no VS Code.
3. Com a extensão Live Server instalada, abra `documento/index.html` e inicie o Live Server a partir dele.

O time roda o front-end com a extensão Live Server do VS Code.

## Estrutura do repositório

```text
e-commerce/
├── NEW ECOMMERCE.zip   # a confirmar — ver observação acima
├── documento/
│   ├── index.html
│   ├── account.html
│   ├── cart.html
│   ├── dashboard.html
│   ├── favorite.html
│   ├── navbar.html
│   ├── assets/
│   └── e-commerce/
└── ROADMAP.md
```

## A confirmar

- Conteúdo do `NEW ECOMMERCE.zip` e se ele deve ser removido do repositório.
- Escopo exato do MVP de back-end do 4º período (tecnologias, APIs, banco de dados).
- Divisão de tarefas do time para a próxima etapa.
