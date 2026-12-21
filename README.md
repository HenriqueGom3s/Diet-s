# Diet's

Aplicação web que monta uma dieta semanal a partir do perfil de cada pessoa e gera a lista de compras.

![Dieta da semana](docs/dieta.png)

*As imagens usam dados fictícios.*

## Por que existe

Criei o Diet's para organizar as refeições de casa e melhorar a nossa alimentação no dia a dia.

## O que faz

- **Calcula as estimativas de energia** pela fórmula de Mifflin-St Jeor, considerando nível de atividade e objetivo.
- **Gera sete dias de refeições**, buscando a meta calórica e evitando repetir pratos.
- **Permite trocar uma refeição** por outra de calorias próximas.
- **Gera a lista de compras** da semana, somada e agrupada por tipo de item.
- **Registra o peso** e mostra a evolução em um gráfico.
- **Tem busca de receitas** por cozinha, refeição, calorias, proteína e tempo de preparo.
- **Usa login**, com um plano para cada usuário.

| Visão geral | Lista de compras |
|---|---|
| ![Visão geral](docs/visao-geral.png) | ![Lista de compras](docs/compras.png) |

## Tecnologias

- HTML, CSS e JavaScript, sem framework
- Supabase: banco PostgreSQL e autenticação
- Gráfico de peso em SVG, sem biblioteca

## Como rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/HenriqueGom3s/Diet-s.git
   ```
2. Crie um projeto no [Supabase](https://supabase.com) com as tabelas `profiles`, `recipes`, `meal_plans`, `shopping_list` e `weight_history`. Os campos usados estão no `index.html`.
3. Configure as regras de acesso (RLS) para cada usuário ver só os próprios dados.
4. Troque `SUPABASE_URL` e `SUPABASE_ANON_KEY` no `index.html` pelos dados do **seu** projeto. Use somente a chave pública.
5. Cadastre receitas na tabela `recipes` e abra o `index.html` no navegador.

## Limitações

- A troca manual de refeição **ainda não filtra alergias e restrições**. Confira os ingredientes antes de escolher.
- Na geração da dieta, se nenhuma receita atender às restrições, o app pode sugerir uma que não atende.
- Os valores são estimativas e não substituem a orientação de um nutricionista.

## Próximos passos

- [ ] Aplicar alergias e restrições em todas as sugestões
- [ ] Publicar o script de criação do banco
- [ ] Separar HTML, CSS e JavaScript em arquivos

## Sobre o desenvolvimento

Projeto pessoal de [Henrique Gomes Maciel](https://github.com/HenriqueGom3s), desenvolvido com apoio de IA (Gemini e Lovable), principalmente no backend.
