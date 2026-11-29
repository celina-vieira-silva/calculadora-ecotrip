# Calculadora EcoTrip

[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-2ea44f?style=flat-square&logo=github)](https://celina-vieira-silva.github.io/calculadora-ecotrip/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#arquitetura-e-decisões-técnicas)
[![Dependencies](https://img.shields.io/badge/dependencies-0-blue?style=flat-square)](#arquitetura-e-decisões-técnicas)
[![Accessibility](https://img.shields.io/badge/a11y-ARIA%20Live-informational?style=flat-square)](#funcionalidades)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](./LICENSE)

Aplicação web responsiva e acessível em **JavaScript puro (ES6+)** para simulação de pegada de carbono (emissões de $\text{CO}_2$) em deslocamentos urbanos e intermunicipais, considerando distância, ida e volta, modal de transporte, perfil de tráfego e divisão por ocupantes.

- **Demonstração ao vivo:** [celina-vieira-silva.github.io/calculadora-ecotrip](https://celina-vieira-silva.github.io/calculadora-ecotrip/)

---

## Funcionalidades

- **Cálculo parametrizado de emissões ($\text{kg CO}_2$):** Suporta distâncias decimais e alternância entre trajeto simples e **ida e volta**.
- **8 modais de transporte:** Carro a Gasolina, Carro Flex (Etanol), Carro Elétrico, Moto, Ônibus Intermunicipal, Trem / Metrô, Avião e Bicicleta / A pé.
- **Divisão por ocupantes (carona):** Recalcula a emissão *per capita* para veículos individuais conforme o número de passageiros.
- **Multiplicador dinâmico de tráfego:** Aplica fatores de perfil de trajeto (*Normal*, *Urbano Intenso* e *Rodovia Livre*) exclusivamente aos modais sensíveis a congestionamento.
- **Compensação ambiental estimada:** Converte o total emitido em número equivalente de árvores/ano necessárias para absorção ($\approx 15\text{ kg CO}_2/\text{árvore/ano}$).
- **Comparativo visual entre modais:** Renderiza barras proporcionais comparando todos os meios de transporte para a mesma distância informada.
- **Acessibilidade e internacionalização (`pt-BR`):** Validação inline sem alertas bloqueantes, formatação numérica localizada e regiões dinâmicas compatíveis com leitores de tela (`aria-live`).

---

## Modelo de Cálculo e Fatores de Emissão

$$\text{CO}_2\text{ (kg)} = \frac{\text{Distância (km)} \times \text{Fator do Modal} \times \text{Multiplicador de Tráfego}}{\text{Passageiros}}$$

| Meio de Transporte | Fator Médio ($\text{kg CO}_2/\text{km}$) |
| :--- | :---: |
| Bicicleta / A pé | `0,00` |
| Trem / Metrô | `0,01` |
| Ônibus Intermunicipal | `0,03` |
| Carro Elétrico | `0,05` |
| Carro Flex (Etanol) | `0,09` |
| Moto | `0,10` |
| Carro a Gasolina | `0,18` |
| Avião | `0,25` |

---

## Arquitetura e Decisões Técnicas

| Aspecto | Decisão |
| :--- | :--- |
| **Stack** | HTML5 semântico, CSS3 (Custom Properties + Flexbox) e JavaScript ES6+ puro |
| **Dependências** | Zero bibliotecas ou bundlers externos — carregamento instantâneo em qualquer navegador |
| **Acessibilidade** | Labels explícitos, feedback de erro inline e anúncios dinâmicos via `aria-live` |
| **Deploy** | Publicação estática via GitHub Pages |

```text
calculadora-ecotrip/
├── index.html          # Estrutura semântica e atributos ARIA
├── style.css           # Design tokens (CSS variables), layout responsivo e animações
├── script.js           # Motor de cálculo, validação e renderização do comparativo
├── .editorconfig       # Padronização de formatação
├── .gitignore
├── LICENSE
└── README.md
```

---

## Como Executar Localmente

```bash
git clone https://github.com/celina-vieira-silva/calculadora-ecotrip.git
cd calculadora-ecotrip
```

Abra o arquivo `index.html` diretamente no navegador ou sirva a pasta com um servidor estático (ex.: `npx serve .` ou extensão **Live Server**).

---

## Licença

Distribuído sob a licença **MIT**. Consulte [LICENSE](./LICENSE) para mais informações.
