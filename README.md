# ghg-land-use-gee

# GHG & Land Use — Google Earth Engine e Python

Repositório dedicado a estudos, experimentos computacionais e análises espaciais sobre **Gases de Efeito Estufa (GHG)**, **estoque de carbono** e **uso e cobertura da terra (LULC)** utilizando **Python**, **Google Earth Engine (`ee`)** e **`geemap`** no Google Colab.

## Escopo dos Estudos

* Estimativa e modelagem espacial de biomassa e estoque de carbono.
* Dinâmica de uso e cobertura da terra (LULC) e mudanças de uso do solo.
* Séries temporais de sensores ópticos e índices espectrais aplicados a inventários ambientais e monitoramento digital (dMRV).

## Estrutura do Repositório

* `notebooks/` — Cadernos Jupyter/Colab com os estudos completos, análises e visualizações interativas.
* `scripts/` — Rotinas e funções auxiliares reutilizáveis em Python.
* `outputs/` — Figuras de apoio, tabelas resumidas e resultados leves.

## Índice de Notebooks

| Notebook | Tema Principal | Área / Recorte |
| :--- | :--- | :--- |
| `carbon_stock_robust_regression_sp.ipynb` | Estimativa de estoque de carbono via regressão linear robusta (Sentinel-2 + Dynamic World + WCMC) | Mata Atlântica (SP) |

*(Novos estudos serão adicionados à tabela acima conforme o andamento das pesquisas.)*

## Ambiente e Dependências

Os notebooks foram estruturados para execução no **Google Colab**, utilizando uma conta habilitada no **Google Earth Engine** e um projeto ativo no Google Cloud.

```bash
pip install earthengine-api geemap
