# 🎮 PLAY TEA

![Logo do PLAY TEA](assets/images/logo.png)

Jogo de labirinto em **Python + Pygame**, desenvolvido como Trabalho de Graduação (TG) na **FATEC Barueri**, voltado a crianças com Transtorno do Espectro Autista (TEA). A criança guia o personagem pelo caminho de pontinhos até a chegada, em fases pensadas para serem calmas, previsíveis e repetíveis.

## ✨ O que o jogo tem

- **3 fases** com personagens (cachorrinho e gatinho), sistema de pontos e repetições por fase
- **Acessibilidade:** fonte **OpenDyslexic** em toda a interface, cores dos pontinhos configuráveis e escolha de música
- **Configurações persistentes** salvas em JSON (nome da criança e do responsável, cor, música)
- **Modo edição de fases:** posicionar pontinhos, criar linhas retas, mover início/chegada e salvar a fase editada em JSON
- **Áudio:** músicas de fundo e som de vitória (pygame.mixer)
- **Tela redimensionável** com resolução virtual escalonada
- **Build web** para itch.io via pygbag (ver `README_WEB.md`) e workflow de build de APK no GitHub Actions

## ▶️ Como rodar

Pré-requisito: Python 3.10+

```bash
git clone https://github.com/Denilson-C/play-tea.git
cd play-tea
pip install -r requirements.txt
python main.py
```

## 🛠️ Tecnologias

- Python · Pygame 2.5.2
- JSON para configurações e fases editadas
- pygbag (build web) · GitHub Actions (build APK)

## 👥 Desenvolvedores

Projeto em equipe desenvolvido na FATEC Barueri:

- Denilson Conceição de Oliveira — [LinkedIn](https://www.linkedin.com/in/denilson-co)
- Jonathas Yoshioka Olsen Trajano da Silva
- Leonardo Zanata de Jesus
- Matheus Garcia Bertoi

## 💡 O que este projeto demonstra

Desenvolvimento de um jogo completo do zero: loop de jogo e máquina de estados (menu, seleção de fase, jogo, configurações, edição), persistência de dados em JSON, tratamento de áudio e fontes com fallback, preocupação com acessibilidade (fonte para dislexia, personalização sensorial) e empacotamento para web e Android.
