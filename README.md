# 🍩 Calculadora de IMC — Os Simpsons

Uma calculadora interativa de Índice de Massa Corporal (IMC) inspirada no universo de **Os Simpsons**, desenvolvida em um único arquivo HTML (`index.html`) com Tailwind CSS e JavaScript Vanilla.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## ✨ Funcionalidades

- **Cálculo completo de IMC:** Aplica a fórmula $\text{IMC} = \frac{\text{peso}}{\text{altura}^2}$ com validação de entrada e formatação numérica no padrão brasileiro (vírgula decimal).
- **Conversão inteligente de altura:** Aceita medidas informadas tanto em **metros** (`1,75`) quanto em **centímetros** (`175`).
- **Classificação oficial da OMS:** Exibe o resultado nas 6 faixas padrão (*Abaixo do peso*, *Peso normal*, *Sobrepeso*, *Obesidade Grau I*, *Obesidade Grau II* e *Obesidade Grau III*) com barra visual e ponteiro dinâmico animado.
- **Equivalência em Donuts:** Converte o peso informado na quantidade equivalente de rosquinhas (considerando 200 g por donut) acompanhada de frases temáticas do Homer Simpson.
- **Atalhos de personagens:** Botões rápidos para simular o IMC de Homer, Marge, Bart e Ned Flanders com um clique.
- **Arquitetura Single-File:** Todo o código (marcação, estilização e lógica) está contido exclusivamente no arquivo `index.html`, sem necessidade de etapa de build ou instalação de dependências.

## 🛠️ Tecnologias Utilizadas

- **HTML5 Semântico** com atributos de acessibilidade (`aria-live`, `role="alert"`, `label`).
- **Tailwind CSS (via CDN)** com paleta de cores e tipografia customizadas (*Kavoon* e *Truculenta* via Google Fonts).
- **JavaScript Vanilla (ES6+)** para manipulação do DOM, validações e cálculos em tempo real.

## 🚀 Como Executar

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/calculadora-imc-simpsons.git](https://github.com/seu-usuario/calculadora-imc-simpsons.git)