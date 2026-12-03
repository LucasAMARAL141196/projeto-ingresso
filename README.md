<h1 align="center">🎟️ e-Ticket</h1>

<p align="center">
  Página de compra de ingressos com controle de estoque em tempo real, feita com HTML, CSS e JavaScript puro.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Projeto-Acad%C3%AAmico-blue?style=for-the-badge" alt="Projeto acadêmico">
</p>

<p align="center">
  <a href="https://lucasamaral141196.github.io/projeto-ingresso/">🔗 <b>Acesse o projeto online</b></a>
</p>

---

## 📌 Sobre o projeto

O **e-Ticket** simula a tela de venda de ingressos de um evento. O usuário escolhe o tipo de ingresso e a quantidade, clica em **Comprar**, e o sistema atualiza automaticamente o estoque disponível de cada setor.

Foi desenvolvido durante o meu curso de **Análise e Desenvolvimento de Sistemas (ADS)** para praticar **front-end**, **manipulação do DOM** e **lógica de programação** em JavaScript, sem frameworks ou bibliotecas, além de reproduzir um layout a partir de um design pronto.

## ✨ Funcionalidades

- 🎫 **Escolha do tipo de ingresso**: Pista, Cadeira superior ou Cadeira inferior
- 🔢 **Seleção da quantidade** de ingressos
- 📉 **Atualização do estoque** na tela a cada compra
- ⛔ **Bloqueio de compra** quando a quantidade pedida é maior que a disponível
- 💬 **Mensagens de retorno** ao usuário (compra realizada ou quantidade indisponível)

### Estoque inicial

| Setor | Ingressos disponíveis |
|-------|:---------------------:|
| Pista | 100 |
| Cadeira superior | 200 |
| Cadeira inferior | 400 |

## 🛠️ Tecnologias

- **HTML5**: estrutura semântica (`header`, `main`, `section`, `form`)
- **CSS3**: Flexbox, gradientes, posicionamento absoluto, imagens de fundo e SVGs
- **JavaScript (ES6)**: manipulação do DOM, eventos e funções
- **Google Fonts**: tipografia (Chakra Petch e Inter)

## 📂 Estrutura do projeto

```
projeto-ingresso/
├── assets/
│   ├── PNG/
│   └── SVG/
├── styles/
│   ├── _reset.css
│   └── style.css
├── index.html
└── app.js
```

- `_reset.css`: remove as margens e espaçamentos padrão do navegador, padroniza o `box-sizing`, tira os marcadores das listas e esconde as setinhas do campo numérico, para a página ficar igual em qualquer navegador.
- `style.css`: estilos da página.
- `app.js`: lógica de compra e atualização do estoque.

## 🚀 Como executar

Não é necessário instalar nada.

```bash
# 1. Clone o repositório
git clone https://github.com/LucasAMARAL141196/projeto-ingresso.git

# 2. Entre na pasta do projeto
cd projeto-ingresso
```

Depois, abra o arquivo `index.html` no navegador (clique duas vezes nele ou use a extensão *Live Server* do VS Code).

## 🧠 Como funciona a compra

1. O usuário escolhe o tipo de ingresso e informa a quantidade.
2. A função `comprar()` identifica o setor selecionado e chama a função correspondente.
3. Essa função lê o estoque atual direto da tela e compara com a quantidade pedida.
4. Se houver ingressos suficientes, o estoque é atualizado e a compra é confirmada. Caso contrário, aparece o aviso de quantidade indisponível.

## 📚 Conceitos praticados

- Manipulação do DOM (`getElementById`, `textContent`, `value`)
- Eventos com `onclick`
- Conversão de tipos com `parseInt`
- Estruturas condicionais (`if / else if / else`)
- Funções e separação de responsabilidades
- Layout com Flexbox e posicionamento (`absolute` / `relative`)
- Uso de reset CSS, fontes externas, imagens e SVG

## 🔮 Próximos passos

- [x] Validar o campo de quantidade (vazio, zero, negativo e acima do limite de 10)
- [ ] Refatorar as três funções de compra em uma única função reutilizável
- [ ] Guardar o estoque em um objeto JavaScript, em vez de ler da tela
- [ ] Trocar `alert` por mensagens na própria página
- [ ] Tornar o layout **responsivo** (celulares e tablets) com media queries
- [ ] Trocar `onclick` no HTML por `addEventListener` no JavaScript
- [ ] Salvar o estoque no `localStorage`
- [ ] Publicar a versão online com GitHub Pages

## 👨‍💻 Autor

**Lucas Gilson Amaral Santos**
Estudante de Análise e Desenvolvimento de Sistemas (Cursando)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucas-amaral-08112b35a)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LucasAMARAL141196)

---

<p align="center">Feito com 💙 e muito aprendizado durante a graduação.</p>
