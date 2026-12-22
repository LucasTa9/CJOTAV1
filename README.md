# Adalgusta

<p>
  <img src="https://img.shields.io/badge/JavaScript-1F2937?style=flat-square" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Phaser_3.80.1-1F2937?style=flat-square" alt="Phaser 3.80.1" />
  <img src="https://img.shields.io/badge/Vite_6-1F2937?style=flat-square" alt="Vite 6" />
  <img src="https://img.shields.io/badge/JSON-374151?style=flat-square" alt="JSON" />
  <img src="https://img.shields.io/badge/Projeto_Acad%C3%AAmico-2026-374151?style=flat-square" alt="Projeto Acadêmico 2026" />
</p>

Jogo 2D de exploração, furtividade e quebra-cabeças com temática *sci-fi*, desenvolvido como projeto acadêmico no curso de **Tecnologia em Análise e Desenvolvimento de Sistemas** (**IFSP — Campus Campos do Jordão**), na disciplina de **Tópicos Avançados 1**.

---

## Visão Geral

Em **Adalgusta**, o jogador assume o controle simultâneo e assimétrico de dois personagens — **Mauro** e o mascote cibernético **Tobi** — com o objetivo de invadir e explorar um laboratório controlado por uma inteligência artificial hostil, superando sentinelas, bloqueios lógicos e desafios até a batalha final.

O projeto foi construído para aplicar conceitos de engenharia de software e programação orientada a objetos em uma aplicação interativa real, priorizando modularidade, separação de responsabilidades e desacoplamento de dados.

---

## Principais Funcionalidades e Mecânicas

- **Controle assimétrico simultâneo:** coordenação entre **Mauro** (teclado) e **Tobi** (mouse) para explorar ambientes e resolver puzzles cooperativos.
- **Exploração e progressão *lock-and-key*:** 10 salas encapsuladas com desafios progressivos e desbloqueio de áreas.
- **Inteligência artificial de sentinelas:** comportamento de inimigos gerenciado por **Máquinas de Estados Finitos (FSM)**.
- **Minijogos integrados:** desafios de *hacking* por sequência de cores, reparo elétrico e terminais com senha.
- **Batalha final:** confronto contra o chefe (`ChefaoFinal`) com projéteis direcionados/teleguiados.
- **Ambiente e imersão:** iluminação radial dinâmica (`desenharLuzRadial`) e gerenciamento de trilhas sonoras de fundo (`gerenciarBGM`).
- **Dados desacoplados:** inventário e narrativa estruturados em **JSON**, facilitando ajustes de conteúdo sem alterar a lógica principal.

---

## Controles

| Personagem | Entrada |
| :--- | :--- |
| **Mauro** | Teclado |
| **Tobi** *(mascote cibernético)* | Mouse |

---

## Arquitetura do Projeto

O código segue princípios de **Programação Orientada a Objetos (POO)** e arquitetura modular, documentado com **Diagrama de Classes UML**, separando o fluxo do jogo, as entidades e os cenários:

- **`Scenes`** — gerenciamento das cenas e do fluxo de estados da aplicação.
- **`Entities`** — classes responsáveis pelos personagens e inimigos, incluindo `Player`, `PetRobot`, `EnemyRobot` e `ChefaoFinal`.
- **`Rooms`** — encapsulamento das 10 salas do laboratório e de suas interações específicas.
- **Dados em `JSON`** — armazenamento externo do conteúdo de inventário e narrativa.

---

## Tecnologias Utilizadas

| Camada | Tecnologia |
| :--- | :--- |
| **Linguagem** | JavaScript |
| **Motor de jogo** | Phaser `3.80.1` |
| **Build e servidor de desenvolvimento** | Vite `6` |
| **Estrutura de dados** | JSON |
| **Modelagem** | Diagrama de Classes UML |

---

## Pré-requisitos

- [Node.js](https://nodejs.org/) (com `npm`) instalado na máquina
- Git (para clonar o repositório)
- Navegador web atualizado

---

## Como Executar Localmente

1. Clone o repositório e acesse a pasta do projeto:

```bash
git clone [https://github.com/LucasTa9/CJOTAV1.git](https://github.com/LucasTa9/CJOTAV1.git)
cd CJOTAV1
```

2. Instale as dependências:

```bash
npm install
```

3. Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

4. Abra o endereço exibido no terminal (por padrão, `http://localhost:5173/`) no navegador.

---

## Contexto Acadêmico

- **Instituição:** Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (IFSP) — Campus Campos do Jordão
- **Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas (ADS)
- **Disciplina:** Tópicos Avançados 1
- **Ano:** 2026

---

## Autor

**Lucas Tadeu**  
- GitHub: [github.com/LucasTa9](https://github.com/LucasTa9)
- LinkedIn: [linkedin.com/in/lucas-tadeu-a27425229](https://www.linkedin.com/in/lucas-tadeu-a27425229)
- E-mail: [lucastade3369@gmail.com](mailto:lucastade3369@gmail.com)
