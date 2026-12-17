# ME de Computação Visual: desenho de figuras com OpenCV

Trabalho em grupo da disciplina de Computação Visual (abril de 2023). O objetivo era desenhar uma cena (um catavento com sol, nuvem, lua e estrela) usando primitivas do OpenCV e aplicar transformações geométricas (translação, rotação e escala) pelo teclado.

## Conteúdo

| Arquivo | O que é |
| --- | --- |
| `me-computacao-visual.ipynb` | Notebook (também publicado no Kaggle) com as definições e os primeiros desenhos, exibidos com Matplotlib |
| `catavento.py` | Programa em janela do OpenCV com o laço principal que lê o teclado |

## Como rodar

Pré-requisitos: Python 3.9+.

```bash
python -m venv .venv
source .venv/bin/activate      # no Windows: .venv\Scripts\activate
pip install -r requirements.txt

python catavento.py            # abre a janela; Esc fecha
jupyter notebook me-computacao-visual.ipynb   # opcional, para o notebook
```

## Estado do projeto

Projeto acadêmico encerrado. As funções de translação, rotação e escala (`translate`, `rotate`, `scale`) e os objetos 4 e 5 ficaram como esboço.

## Stack

Python, OpenCV, NumPy, Matplotlib, Jupyter.

## Autores

- Gustavo Pereira de Oliveira
- Guilherme Gonzaga Baltieri
- Emanuel Henrique Falcão Albuquerque

## Licença

GPL-3.0, veja [LICENSE](LICENSE).
