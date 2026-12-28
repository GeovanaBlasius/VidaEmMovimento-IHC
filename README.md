<p align="center">
  <img src="image.png" alt="Vida em Movimento" width="100%">
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue?logo=python)
![PySide6](https://img.shields.io/badge/PySide6-Qt-green)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose-orange)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

</p>

# Vida em Movimento

Aplicação desktop que guia **idosos** em exercícios de alongamento usando só a webcam: o sistema detecta a postura em tempo real, corrige o movimento e conta as repetições.

## Sobre o projeto

Trabalho da disciplina de **Interação Humano-Computador (IHC)** do curso de Ciência da Computação do Instituto Federal Catarinense — Campus Rio do Sul, com foco em acessibilidade, usabilidade e qualidade da experiência do usuário. A primeira versão está em [VidaEmMovimento-Prototipo](https://github.com/GeovanaBlasius/VidaEmMovimento-Prototipo).

### Objetivos

- Promover a consciência corporal.
- Auxiliar na execução correta dos exercícios.
- Dar feedback em tempo real.
- Incentivar a prática segura de alongamentos.
- Oferecer uma interface simples e acessível para o público idoso.

## Funcionalidades

- Detecção corporal em tempo real com MediaPipe Pose (`pose_landmarker_full.task`).
- Vídeo demonstrativo do exercício ao lado da imagem da câmera.
- Mensagens de correção graduadas ("Continue subindo...", "Quase lá!", "Estique o braço — mantenha-o reto").
- Três níveis de dificuldade (fácil, médio, difícil), que mudam a tolerância angular e o tempo de execução.
- Contagem automática de repetições (meta de 10) nos exercícios de elevação; tempo de permanência na inclinação lateral.
- Troca automática de lado (esquerdo/direito) e tela final de conclusão.

### Exercícios disponíveis

| Exercício | Tipo | Objetivo |
|---|---|---|
| Elevação Frontal Unilateral | repetições | Mobilidade dos ombros |
| Elevação Lateral Bilateral | repetições | Fortalecimento dos membros superiores |
| Inclinação Lateral | permanência | Alongamento do tronco |

### Fluxo da aplicação

```text
Tela Inicial → Escolha da Dificuldade → Execução do Exercício → Tela Final
                                         ├── vídeo demonstrativo
                                         ├── captura da webcam
                                         ├── detecção da postura
                                         ├── correção em tempo real
                                         └── contagem das repetições
```

## Instalação (usuário final)

Não é preciso instalar Python. Baixe o instalador para Windows na página de [Releases](https://github.com/GeovanaBlasius/VidaEmMovimento-IHC/releases/latest), execute e siga as etapas.

> O Windows pode exibir um aviso de segurança. Clique em **Mais informações → Executar assim mesmo**.

## Executando pelo código-fonte

### Pré-requisitos

- Python 3.11 ou 3.12 (o `numpy` fixado exige 3.11+ e o `mediapipe==0.10.14` tem pacotes até o 3.12)
- Webcam

### Passos

```bash
git clone https://github.com/GeovanaBlasius/VidaEmMovimento-IHC.git
cd VidaEmMovimento-IHC
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

O modelo `pose_landmarker_full.task` e os vídeos dos exercícios já estão no repositório. Os parâmetros (tolerâncias, metas, resolução da câmera, mensagens) ficam em `src/config.py`.

## Tecnologias

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem principal |
| PySide6 6.11 | Interface gráfica (Qt) |
| MediaPipe 0.10.14 | Detecção corporal |
| OpenCV 4.13+ | Captura e processamento de vídeo |
| NumPy 2.4 | Cálculos geométricos |
| PyInstaller | Geração do executável (o código já trata o modo "frozen") |

## Testes

Não há testes automatizados. A avaliação de usabilidade foi feita com um questionário, gerado pelo script do Google Apps Script em [`docs/criar_formulario.gs`](docs/criar_formulario.gs).

## Estrutura do projeto

```text
.
├── main.py                       # ponto de entrada (abre a janela maximizada)
├── requirements.txt
├── pose_landmarker_full.task     # modelo do MediaPipe
├── assets/
│   ├── Aviso.png
│   └── exercicios/               # vídeos demonstrativos
├── docs/
│   ├── API.md
│   ├── estrutura.md
│   └── criar_formulario.gs       # questionário de avaliação
└── src/
    ├── config.py                 # caminhos, tolerâncias, metas e mensagens
    ├── core/
    │   ├── analisador.py         # detecção de pose
    │   ├── camera/  video/       # captura da webcam e do vídeo demonstrativo
    │   ├── controle/             # controlador, estado e validador do exercício
    │   ├── exercicios/           # um arquivo por exercício + fábrica
    │   └── processamento/
    └── interface/
        ├── app.py  tema.py  feedback_visual.py
        ├── telas/                # inicial, dificuldade, exercício, final
        └── widgets/              # painéis de câmera, vídeo, mídia e feedback
```

## Status e próximos passos

Versão 1.0.0 publicada em Releases. Próximos passos possíveis:

- Atualizar `docs/estrutura.md` e `docs/API.md`, que ainda descrevem a organização antiga (`src/vision/`, `telas.py`).
- Testes unitários para os cálculos de ângulo e para os validadores dos exercícios.
- Mais exercícios e opção de áudio nas mensagens de correção.

## Equipe

- **Geovana Blasius** — [GitHub](https://github.com/GeovanaBlasius)
- **Davi Bianchi Ayres** — [GitHub](https://github.com/Davibianchi01)
- **Miguel Antonio Campos de Oliveira** — [GitHub](https://github.com/MiqueasGames)
- **Pablo Alexandre Moraes de Oliveira** (citado no `LICENSE`)

## Licença

Licenciado sob a [Licença MIT](LICENSE). Veja também [NOTICES.md](NOTICES.md) para as licenças das bibliotecas de terceiros.

<div align="center">

Desenvolvido para a disciplina de **Interação Humano-Computador (IHC)**

**INSTITUTO FEDERAL CATARINENSE — CAMPUS RIO DO SUL**

</div>
