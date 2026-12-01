# FaltaOquê? – Onboarding
Boas-vindas à organização do **FaltaOquê?**

## Sobre o projeto
> Trabalho de Conclusão de Curso feito para ajudar na organização do consumo doméstico. Esse projeto permite cadastrar os produtos da despensa, montar listas de compras e acompanhar os gastos com gráficos e relatórios.

O projeto foi desenvolvido por cinco integrantes no curso Técnico em Desenvolvimento de Sistemas da Escola SENAI Suíço-Brasileira "Paulo Ernesto Tolle", em São Paulo, 2026.
<br>

## :boom: Objetivo
### Com o desenvolvimento do FaltaOquê? buscamos atingir os seguintes objetivos:
- Facilitar o gerenciamento dos produtos comprados por meio do controle de quantidade e data de validade;
- Possibilitar que múltiplos usuários tenham acesso à mesma despensa;
- Montar listas de compras com base nos produtos em falta e nos dados coletados sobre os hábitos de compra;
- Tornar as idas ao mercado mais eficientes, com sugestões de mercado mais próximo, de marcas mais compradas ou de melhor custo-benefício;
- Gerar gráficos e relatórios de gastos e de variação de preços para análise.

### :sparkles: Destaques do aplicativo

| Destaque | Como funciona |
| --- | --- |
| **Cadastro pela nota fiscal** | Dá para adicionar produtos escaneando o QR Code da nota fiscal eletrônica (NFC-e de São Paulo). Antes de confirmar a entrada na despensa, o app mostra os itens lidos e compara com os que estavam planejados. |
| **Despensa compartilhada** | Com o convite, várias pessoas usam a mesma despensa e as mesmas listas de compras, sempre atualizadas. |
| **Avisos na hora certa** | O app notifica quando a validade de um produto está próxima. |
| **Análise de consumo** | O dashboard mostra os gastos por período, mercado e categoria, além da variação de preços, para a despensa que você escolher. |
| **Segurança** | As senhas são guardadas com hash BCrypt, nunca em texto puro. |
| **Plataforma** | O Android é a plataforma principal e já tem APK disponível. |
<br>

## Repositórios
| Repositório | Descrição |
| --- | --- |
| [faltaoque.Mobile](https://github.com/falta-o-que/faltaoque.Mobile) | Aplicativo mobile, com versão para Android | 
| [faltaoque.API](https://github.com/falta-o-que/faltaoque.API) |  API REST e banco de dados |
| [faltaOque.landing](https://github.com/falta-o-que/faltaOque.landing) | Landing page de apresentação do projeto | 
<br>
 
## :love_letter: Links úteis
- **Landing page:** <https://faltaoque.vercel.app/>
- **Baixar o app (Android):** o APK fica na página de *releases* do repositório [faltaoque.Mobile](https://github.com/falta-o-que/faltaoque.Mobile/releases).
<br>

## :nail_care: Tecnologias utilizadas

### **Front-end**  
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/Expo-1C2024?style=flat-square&logo=expo&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![React Navigation](https://img.shields.io/badge/React_Navigation-6B52AE?style=flat-square) 

### **API/Back-end**  
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) 

### **Banco de dados** 
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![drawDB](https://img.shields.io/badge/drawDB-555555?style=flat-square) ![draw.io](https://img.shields.io/badge/draw.io-F08705?style=flat-square&logo=diagramsdotnet&logoColor=white) 

### **Landing page** 
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat-square&logo=sass&logoColor=white) 

### **Hospedagem** 
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
 
### **Design e planejamento** 
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white) ![Project Model Canvas](https://img.shields.io/badge/Project_Model_Canvas-4A5568?style=flat-square) ![Scrum](https://img.shields.io/badge/Scrum-009FDA?style=flat-square&logo=scrumalliance&logoColor=white) ![Trello](https://img.shields.io/badge/Trello-0052CC?style=flat-square&logo=trello&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)

### **Versionamento** 
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) 
<br>

<br>

## :octopus: Práticas de Git e GitHub
 
### Fluxo de trabalho
 
- Cada pessoa trabalha em uma **branch própria**.
- As alterações chegam ao código principal por **Pull Request**, usando o template do repositório.
- Para entrar na `develop`, o PR precisa da aprovação de **pelo menos uma pessoa**; para entrar na `main`, de **duas**.
### Tipos de commit
 
Usamos o formato `tipo: descrição curta`. Os tipos são:
 
| Tipo | Quando usar |
| --- | --- |
| `feat` | Quando o commit adiciona um **novo recurso**. |
| `fix` | Quando o commit **corrige um problema** (bug). |
| `docs` | Quando há **mudanças na documentação**, como no README do repositório. Não envolve alterações no código. |
| `style` | Quando há ajustes de **formatação do código**, como indentação, espaçamento e nome de variáveis, sem mudar o que o código faz. |
| `refactor` | Quando há **refatorações que não alteram a funcionalidade**, como reorganizar a forma de processar uma parte da tela mantendo o mesmo comportamento, ou melhorar a performance a partir de um *code review*. |
| `chore` | Quando há **tarefas de manutenção**, como build, configurações de administrador e pacotes (por exemplo, incluir um item no `.gitignore`). Não envolve alterações no código. |
