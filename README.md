# Fuxico dos Dados

[![Deploy](https://github.com/marco-jardim/fuxico-dos-dados/actions/workflows/deploy.yml/badge.svg)](https://github.com/marco-jardim/fuxico-dos-dados/actions/workflows/deploy.yml)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

Um repositório que compila e classifica os principais **corretores de dados brasileiros**, sejam eles **comerciais**, **públicos** ou **ilegais**.  
O objetivo é tornar mais transparente como esses atores coletam, processam e divulgam informações pessoais e quais são suas situações legais à luz da LGPD.

## Live Demo

**[https://marco-jardim.github.io/fuxico-dos-dados/](https://marco-jardim.github.io/fuxico-dos-dados/)**

## Screenshot

![Fuxico dos Dados Interface](https://github.com/user-attachments/assets/fuxico-screenshot.png)

*Explore e filtre data brokers brasileiros por categoria, legalidade e tipo de dados coletados.*

## Funcionalidades

- **Catálogo interativo** de data brokers brasileiros
- **Filtros por categoria**: Comerciais, Públicos, Ilegais
- **Exportação CSV** dos dados filtrados
- **100% client-side**: Nenhum dado é enviado a servidores
- **Interface responsiva**: Funciona em desktop e mobile
- **Acessível**: Suporte a leitores de tela

## Estrutura do projeto

Os dados estão organizados em três categorias e são exibidos em tabelas acessíveis no site:

- **Corretores Comerciais** – empresas que atuam no mercado de crédito, marketing ou risco. Muitos operam em áreas cinzentas, pois vendem ou agregam dados pessoais com base em interesses comerciais.
- **Plataformas Públicas** – serviços e portais mantidos pelo governo que divulgam dados de cidadãos e empresas por força de leis de transparência ou registros públicos.
- **Corretores Ilegais** – sites e esquemas de venda de dados que foram derrubados ou proibidos por autoridades brasileiras. Apesar de inativos, são listados como exemplo do mercado clandestino de informação pessoal.

## Instalação

### Pré-requisitos

- Node.js (v18+)
- npm

### Setup

```bash
git clone https://github.com/marco-jardim/fuxico-dos-dados.git
cd fuxico-dos-dados
npm install
```

### Executar localmente

```bash
npm run dev
```

Abra [http://localhost:5173](http://localhost:5173) no navegador.

### Build para produção

```bash
npm run build
```

Os arquivos serão gerados em `dist/`.

## Estrutura de arquivos

```text
fuxico-dos-dados/
  ├─ src/
  │  ├─ App.jsx        # Componente principal
  │  ├─ App.css        # Estilos
  │  ├─ data.js        # Base de dados dos brokers
  │  └─ main.jsx       # Entry point
  ├─ index.html
  ├─ vite.config.js
  ├─ package.json
  └─ .github/workflows/deploy.yml
```

## Contribuindo

Contribuições são bem-vindas! Para adicionar novos data brokers:

1. Fork o repositório
2. Edite `src/data.js` seguindo o schema existente:
   ```javascript
   {
     name: "Nome do Broker",
     legalidade: "Comercial" | "Público" | "Ilegal",
     setor: "Setor de atuação",
     dados: ["Tipo 1", "Tipo 2"],
     link: "https://...",  // opcional para ilegais
     fontes: ["https://fonte1.com", "https://fonte2.com"],
     observacoes: "Notas adicionais"
   }
   ```
3. Abra um Pull Request

### Data brokers faltando (help wanted)

- BigData Corp
- TOTVS
- ClearSale
- Konduto
- Acesso Digital
- DataPrev
- Portais Detran estaduais

## Aviso Legal

Este projeto é apenas para fins educacionais e de conscientização.  
Não armazena nem processa dados pessoais reais.  
Todas as informações listadas são oriundas de notícias e ações públicas documentadas.

## Licença

[GNU GPLv3](LICENSE) © 2025 Marco Jardim
