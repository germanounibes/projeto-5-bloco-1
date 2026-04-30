# 05 — Calculadora de IMC
 
> Usuário preenche peso e altura, JS calcula o IMC e exibe resultado com feedback visual.
 
---
 
## Checklist de desenvolvimento
 
### Estrutura do projeto
- [ ] Criar pasta com `index.html`, `style.css` e `script.js`
- [ ] Pesquisar as faixas de IMC (abaixo do peso, normal, sobrepeso, obesidade)
### HTML semântico
- [ ] Usar `<main>` como container
- [ ] Inputs dentro de `<form>` com `<label for="">` corretos
- [ ] `type="number"` nos inputs de peso e altura
- [ ] Atributos `min` e `max` nos inputs (ex: peso min=1 max=300)
- [ ] Área de resultado separada (escondida no início)
- [ ] Botão de calcular com `<button type="button">`
### JavaScript
- [ ] Variáveis com `const` e `let`
- [ ] JS em arquivo separado
- [ ] Pegar valores dos inputs e converter para número (`parseFloat`)
- [ ] Calcular IMC: `peso / (altura * altura)`
- [ ] Arredondar para 1 casa decimal (`toFixed(1)`)
- [ ] Lógica de faixas com `if/else` retornando a classificação
- [ ] Exibir resultado e classificação na tela
- [ ] Validar inputs: alertar se campos vazios ou valores impossíveis
- [ ] Botão de limpar que reseta tudo
### CSS
- [ ] Variáveis no `:root`
- [ ] Cor do resultado muda conforme a faixa (verde = normal, amarelo = atenção, vermelho = risco)
- [ ] Variável `--cor-resultado` alterada via JS com `setProperty`
- [ ] Barra visual indicando onde o IMC se encaixa nas faixas
- [ ] Transição suave ao exibir o resultado
- [ ] Responsivo para mobile
### Qualidade
- [ ] Não quebra com inputs vazios
- [ ] Não aceita valores negativos ou absurdos
- [ ] Testado com valores reais de diferentes faixas
- [ ] README com print do projeto
---
 
## Resultado esperado
Calculadora que valida os dados, calcula corretamente e comunica o resultado com clareza visual — cor e texto mudando conforme a faixa de IMC. Uso de `setProperty` pra mudar variável CSS via JS consolidado.
 
