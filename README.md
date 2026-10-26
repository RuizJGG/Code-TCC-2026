# Simulação Eletromagnética e Auditoria de Perdas: O Impacto do Truncamento no Mercado Livre e no Escopo 2

Repositório contendo os códigos-fonte e algoritmos desenvolvidos para o **Trabalho de Conclusão de Curso (TCC)** em Engenharia de Energias Renováveis pelo **Instituto Federal de São Paulo (IFSP) – Câmpus Matão**.

## Sobre o Projeto

Este projeto audita computacionalmente o viés matemático gerado pelo truncamento do **Modelo $\pi$ Nominal** frente ao **Modelo $\pi$ Exato** (parâmetros distribuídos hiperbólicos) em linhas de transmissão operando em Extra Alta Tensão (EAT).

A simulação processa **8.760 horas** do ano-base de 2025 para demonstrar como a subestimação de perdas técnicas por aproximações de engenharia gera sérios impactos corporativos:

1. **Governança Ambiental (ESG):** Passivo oculto na contabilização de emissões indiretas de **Escopo 2** (GHG Protocol / ISO 14064-1).
2. **Impacto Financeiro:** Exposição orçamentária não provisionada na liquidação spot do Mercado de Curto Prazo (MCP) da **CCEE** ao Preço de Liquidação das Diferenças (PLD).

## Estrutura dos Códigos

O repositório é composto por três módulos interconectados.

### 1. Pré-Processamento da Curva de Carga (Apêndice B.1)

`script_ons_carga.py` (ou nome do seu arquivo)
Extrai e trata a base de dados bruta (formato Parquet) da medição horária do **Operador Nacional do Sistema Elétrico (ONS)**.

* Isola o subsistema Sudeste/Centro-Oeste.
* Classifica o calendário civil (Dias Úteis, Sábados, Domingos e Feriados Nacionais).
* Converte a curva de potência real para valores em *per unit* (p.u.).

### 2. Extração Estatística do PLD Horário (Apêndice B.2)

`script_ccee_pld.py` (ou nome do seu arquivo)
Rotina para o tratamento do Preço de Liquidação das Diferenças (PLD) divulgado pela **Câmara de Comercialização de Energia Elétrica (CCEE)**.

* Define três cenários paramétricos: **Otimista** (piso mensal), **Base** (média anual global) e **Estresse** (teto mensal).
* Fornece a base de valoração financeira para o déficit energético (R$/ano).

### 3. Simulador Fasorial e Auditoria Principal (Apêndice C)

`main_simulador.py` (ou nome do seu arquivo)
Motor de cálculo vetorizado em **NumPy** ($< 1$ ms de processamento para 8.760 horas).

* Modela a linha de transmissão (Matrizes ABCD Exata e Nominal).
* Resolve o fluxo de potência complexa e perdas de efeito Joule.
* Realiza a integração temporal por **Soma de Riemann Discreta**.
* Audita o **Passivo de Carbono** ($tCO_2e/$ano) via fator médio do SIN (MCTI) e a **Exposição Financeira** no MCP da CCEE.
* Gera painéis gráficos (matplotlib) demonstrando o Efeito Ferranti, limites de tensão do ONS e a inversão de viés conforme o carregamento da linha.

## Como Executar

1. Clone este repositório:

```bash
git clone https://github.com/RuizJGG/TCC-2026.git

```

2. Instale as dependências requeridas:

```bash
pip install numpy pandas matplotlib pyarrow

```

3. Certifique-se de que as bases de dados oficiais do ONS e da CCEE estão alocadas na pasta `dados/` conforme especificado nos scripts.
4. Execute o simulador principal:

```bash
python main_simulador.py

```

## Autor e Agradecimentos

Desenvolvido por **João Gabriel Ruiz Gonçalves** sob orientação do IFSP. O modelo computacional possui código aberto para fomentar a rastreabilidade e a transparência em auditorias climáticas e contábeis no setor elétrico, refutando a justificativa de "alto custo computacional" para aproximações matemáticas.