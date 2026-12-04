# PERIDOT - Painel do Cliente
## O que é esse repositório?

Um projeto acadêmico desenvolvido dentro do Visual Studio Code proveniente do curso de Análise e Desenvolvimento de Sistemas (FIAP). Tem como principal objetivo a criação de uma página web responsiva, relacionada à Fintech idealizada em projetos anteriores. Requisitos obrigatórios: 

<ul>
  <li>HTML5;</li>
  <li>Tailwind CSS;</li>
  <li>Responsividade a diferentes layouts;</li>
  <li>Padronização e identidade visual coerente.</li>
</ul>

## Funcionalidades:

<ul>
  <li>Visualização do saldo disponível;</li>
  <li>Lista de movimentações recentes;</li>
  <li>Atalhos para Pix, transferência, pagamento de boleto e depósito;</li>
  <li>Resumo mensal de entradas e saídas.</li>
</ul>

> [!NOTE]
> Este projeto é um protótipo visual. Os botões e valores exibidos são
> demonstrativos e não estão conectados a uma API ou banco de dados.

## Estrutura do projeto

```text
Projeto-Fintech-FIAP/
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
git clone https://github.com/julianavcunha/Projeto-Fintech-FIAP.git
cd Projeto-Fintech-FIAP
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

## Referência visual

O layout foi baseado em uma interface criada no Figma. Algumas estilizações presentes no design original foram substituídas por alternativas de nível menos avançado, como gradientes, sombras e transparências, porém sem afetar as requisições obrigatórias: 

<img width="1440" height="1024" alt="INSPO" src="https://github.com/user-attachments/assets/d993e6d0-66e5-4e72-9ee6-b5afb5d6b774" />




## Autora

Desenvolvido por [Juliana Cunha](https://github.com/julianavcunha).
