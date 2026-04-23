# Alunos com Deficiência na Rede Municipal de Ensino de São Paulo

Panorama por distrito da cidade de São Paulo a partir da base pública *Perfil das Turmas* da Secretaria Municipal de Educação (SME-SP), com data-base de dezembro de 2025.

## Conteúdo

- **[`render.ipynb`](render.ipynb)** — Notebook completo com método, KPIs, gráficos interativos e tabelas.
- **[`render-relatorio.pdf`](render-relatorio.pdf)** — Versão PDF do relatório, pronta para distribuição.
- **`perfil_das_turmas_122025.csv`** — Base original da SME-SP (dados abertos).

## Visualização online

- **Notebook interativo (recomendado)**: <https://nbviewer.org/github/alexandre-amaral/data-perfil-das-turmas/blob/main/render.ipynb>
- **Versão no GitHub**: [render.ipynb](./render.ipynb)

## Reprodução local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas plotly ipykernel nbconvert kaleido
jupyter nbconvert --to notebook --execute render.ipynb --output render.ipynb
```

## Principais achados

- **30.131** matrículas de alunos com deficiência na rede municipal.
- **96 distritos** analisados, distribuídos entre **13 DREs**.
- Capão Redondo, Jaraguá e Jardim Ângela lideram em número absoluto.

## Licença e fonte

Dados abertos da Secretaria Municipal de Educação de São Paulo. Análise disponibilizada livremente para fins educacionais e de pesquisa.
