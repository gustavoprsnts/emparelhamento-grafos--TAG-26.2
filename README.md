# Emparelhamento Estável Máximo: Alocação de Alunos em Projetos

## Objetivos
Implementar uma solução algorítmica e visual para o problema de alocação estável máxima entre 200 alunos e 50 projetos universitários (limite de 80 vagas), respeitando requisitos mínimos de nota agregada, restrições de capacidade (mínimo de 1 aluno por projeto ativo) e listas de preferência bilaterais. O sistema simula tanto a abordagem orientada aos alunos quanto a orientada aos projetos (definida como proposta final), exibindo a evolução do grafo bipartido ao longo de 10 iterações com busca por caminhos alternados.

## Ferramentas
* **Linguagem:** Python 3.x
* **Manipulação de Grafos e Algoritmos:** `networkx` 
* **Visualização Gráfica:** `matplotlib` 
* **Manipulação de Dados e Saída Tabular:** `pandas` / `tabulate`
* **Base Teórica:** Algoritmo de Gale-Shapley 

# Metodologia e Lógica Proposta

O projeto foi estruturado em duas etapas complementares para equilibrar a estabilidade e a maximização de vagas:

1. **Fase 1 - Emparelhamento Inicial (Gale-Shapley):** 
   - Utilizou-se a variante com propostas para garantir a estabilidade estrita e o respeito às restrições físicas (capacidade de vagas e notas mínimas). O resultado inicial foi de **57 alunos alocados** com **0 pares bloqueantes**.

2. **Fase 2 - Expansão por Caminhos Alternados (BFS):** 
   - Para resolver a ociosidade dos alunos restantes sem violar as regras estruturais, o sistema aplicou um algoritmo de busca em largura (BFS) para executar **realocações em cadeia**. 
   - **Lógica aplicada:** Estudantes já alocados foram deslocados para suas preferências seguintes (2ª ou 3ª opção), abrindo vagas nos projetos mais concorridos