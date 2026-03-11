# DESAFIO-QA-BEEDOO-2026 | Analista de QA Júnior

Este repositório contém a resolução do desafio técnico para a vaga de Analista de Qualidade de Software Júnior. Aqui, apresento a análise, o planejamento e a execução dos testes realizados na aplicação de gestão de cursos.

## 📌 1. Análise Inicial da Aplicação

A aplicação consiste em um módulo de Cadastro e Listagem de Cursos.

**Objetivo:** Permitir que administradores gerenciem o catálogo de cursos, controlando informações como instrutores, datas, vagas e modalidades.

**Principais Fluxos:**
1. Cadastro de novo curso via formulário.
2. Visualização de cursos cadastrados em formato de cards.
3. Exclusão de registros existentes.

## 🚀 2. Análise Crítica e Estratégia de Teste

Como profissional com foco em qualidade e visão de produto, identifiquei que a aplicação encontra-se em um estado instável e inseguro. Minha estratégia foi focar em:

**Integridade de Dados:** Garantir que informações inconsistentes (datas impossíveis, campos vazios) não poluam o banco de dados.

**Segurança (OWASP):** Identificar vulnerabilidades de injeção que podem comprometer a aplicação.

**UX/UI:** Avaliar a responsividade e o feedback visual ao usuário.

### Pontos Críticos Identificados:

- **Falta de Sanitização:** O sistema aceita tags HTML e scripts nos campos de input.
- **Persistência Falha:** O processo de exclusão não é efetivado no servidor.
- **Ausência de Validação de Negócio:** Não há regras para datas ou limites de caracteres.

## 🛠️ 3. Decisões Tomadas para a Criação dos Testes

Para a modelagem dos testes, utilizei:

- **Cenários Positivos:** Para validar o "caminho feliz".
- **Cenários Negativos e de Borda (Edge Cases):** Para testar os limites do sistema (ex: textos gigantes, números negativos).
- **Testes de Segurança:** Focados em XSS e injeção de HTML, aproveitando meu interesse na área de Pentesting.
- **Uso de IA:** A inteligência artificial foi utilizada como suporte para estruturar a escrita em Gherkin, garantindo que a documentação seguisse padrões de mercado, enquanto a análise técnica e a descoberta dos bugs foram feitas de forma manual e exploratória.

## 📄 4. Links de Documentação

Os detalhes dos casos de teste e as evidências estão organizados nos links abaixo:

- **[Planilha de Casos de Teste e Relatório de Bugs](https://docs.google.com/spreadsheets/d/1K7hV0nEVztNTeGBuJLZZ5PLJULqO1EhnJnXeQOOlo3w/edit?usp=sharing)**  
  *Nota: A planilha contém a descrição passo a passo, resultados esperados e o status final de cada teste.*

- **[Pasta de Evidências (Prints e Gravações)](https://drive.google.com/drive/folders/1DzgqXX_qgPOZJ4kyyG-2PoxGpUcYvaXy?usp=sharing)**  
  *Nota: As evidências estão nomeadas conforme o ID do bug/caso de teste e estão disponíveis no Google Drive.*

## 🕵️ 5. Resumo dos Principais Bugs Encontrados

| Severidade | Título do Bug | Impacto |
|---|---|---|
| Crítica | Vulnerabilidade de XSS (Script Injection) | Risco de segurança grave. |
| Crítica | Falha na Exclusão de Cursos | O curso permanece no sistema após o "sucesso" na exclusão. |
| Alta | Cronologia de Datas Invertida | Data de fim anterior à data de início. |
| Alta | Erro 414 (URI Too Long) no Cadastro | Sistema quebra ao enviar textos longos via GET. |
| Média | Quebra de Layout (Responsividade) | Cards desformatados em diferentes resoluções. |

## � 6. Sugestões de Evolução (PO View)

Como sugestão de evolução do produto, além das correções técnicas, recomendo a implementação de um filtro de busca na listagem e a validação de formato de URL para o campo de imagem, melhorando a experiência do usuário final.

## �👩‍💻 Autora

**Ana Flávia Kunzendorff**

- Estudante de Desenvolvimento de Software Multiplataforma (FATEC).
- Tech Lead Manager em projetos voluntários e aspirante a Product Owner.