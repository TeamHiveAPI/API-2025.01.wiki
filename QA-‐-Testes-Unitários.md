## 📌 Teste - Atividade SCRUM-2: Implementar CRUD de Estações Metereológicas (Sem Update)

### ✅ 1. Validação de Inputs
- Nenhum campo deve aceitar valores vazios e deve exibir erro ao tentar submeter sem preenchê-lo.
- O campo **CEP** deve aceitar apenas números e ser formatado no padrão `XXXXX-XXX`
- O campo **"Número"** deve aceitar apenas números.
- Os campos **Latitude** e **"Longitude"** devem aceitar apenas números e impedir a inserção de letras ou caracteres especiais.
- Os campos **Rua**, **Bairro** e **Cidade** devem aceitar somente texto.
- Caso qualquer campo obrigatório não seja preenchido, um **erro visual** deve ser exibido ao lado do input correspondente.

---

### ✅ 2. Testes de Formatação
- O **CEP** inserido deve ser automaticamente formatado para o padrão `XXXXX-XXX`.
- O **endereço formatado** deve exibir o endereço corretamente, no formato `Rua, Número - Bairro, Cidade - CEP`
- O **número** deve permanecer somente numérico, mesmo ao tentar inserir letras ou caracteres especiais.

---

## ✅ 3. Testes de Comportamento da Interface
- A seleção do **estado inicial (Ativo/Desativado)** deve alterar corretamente o estado da variável `status`.
- Ao **selecionar sensores** na lista suspensa, os valores devem aparecer corretamente no input.
- Se um **sensor for desmarcado**, ele deve ser removido da lista de seleção.

