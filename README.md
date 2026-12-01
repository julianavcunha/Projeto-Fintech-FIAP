# Peridot — Painel do Cliente

Projeto acadêmico de uma interface de internet banking, desenvolvido para uma
atividade da FIAP. A aplicação apresenta um painel financeiro responsivo com
saldo, movimentações recentes, ações rápidas e resumo mensal.

O objetivo do projeto é praticar a construção de interfaces com HTML semântico
e Tailwind CSS, adaptando uma referência visual criada no Figma para uma
implementação compatível com diferentes tamanhos de tela.

## Funcionalidades

- Visualização do saldo disponível
- Lista de movimentações recentes
- Atalhos para Pix, transferência, pagamento de boleto e depósito
- Resumo mensal de entradas e saídas
- Navegação horizontal entre áreas da conta
- Layout responsivo para dispositivos móveis e desktop
- Elementos com estados de `hover` e transições simples

> Este projeto é um protótipo visual. Os botões e valores exibidos são
> demonstrativos e não estão conectados a uma API ou banco de dados.

## Tecnologias utilizadas

- HTML5
- Tailwind CSS 4
- Tailwind CSS CLI
- Google Fonts — Nunito
- npm

## Responsividade

A interface foi construída seguindo uma abordagem mobile first. O layout foi
testado em viewports de:

- 320 px
- 375 px
- 430 px
- Desktop

Em telas menores, os componentes são reorganizados verticalmente, as ações
rápidas são exibidas em duas colunas e as abas da conta podem ser navegadas
horizontalmente sem causar rolagem na página inteira.

## Estrutura do projeto

```text
Fintech---FIAP/
├── dist/
│   ├── css/
│   │   └── styles.css    # CSS gerado pelo Tailwind
│   └── index.html        # Página principal
├── src/
│   └── input.css         # Arquivo de entrada do Tailwind
├── package.json
├── package-lock.json
└── README.md
```

## Como executar

### Pré-requisitos

- Node.js instalado
- npm instalado

### Instalação

Clone o repositório:

```bash
git clone https://github.com/julianavcunha/Fintech---FIAP.git
cd Fintech---FIAP
```

Instale as dependências:

```bash
npm install
```

Compile o CSS:

```bash
npm run build:css
```

Depois, abra o arquivo `dist/index.html` no navegador. Também é possível usar
uma extensão como Live Server no VS Code.

## Desenvolvimento

Para recompilar o CSS automaticamente enquanto o HTML é alterado, execute:

```bash
npm run watch:css
```

As classes do Tailwind devem ser editadas em `dist/index.html`. O arquivo
`dist/css/styles.css` é gerado automaticamente e não deve ser alterado
manualmente.

## Acessibilidade

O projeto utiliza:

- Elementos semânticos, como `header`, `nav`, `main`, `section` e `aside`
- Hierarquia de títulos
- Textos alternativos e elementos decorativos ocultos de leitores de tela
- Rótulos acessíveis em botões que possuem apenas ícones
- Contraste entre textos, fundos e componentes interativos

## Referência visual

O layout foi baseado em uma interface criada no Figma. Alguns efeitos avançados
da referência foram adaptados para gradientes, sombras e transparências
disponíveis no Tailwind CSS, mantendo o código adequado ao escopo da atividade.

## Autora

Desenvolvido por [Juliana Cunha](https://github.com/julianavcunha).
