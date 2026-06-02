# NutriCalc — Calculadora de Macros

Aplicação web de cálculo de macronutrientes baseada nos princípios de nutrição de alta performance.

## Funcionalidades

- Cálculo de BMR (Mifflin-St Jeor) e TDEE personalizados
- 5 objectivos: Cutting Agressivo, Cutting Moderado, Recomposição Limpa, Manutenção, Surplus Limpo
- Breakdown completo de macros com gráfico visual
- Ciclagem calórica para Recomposição (dias treino vs descanso)
- Água, fibra e cafeína calculados automaticamente
- Regras de ajuste personalizadas por objectivo
- Documento de referência completo integrado

## Deploy no Vercel via GitHub

### 1. Cria o repositório no GitHub
```bash
git init
git add .
git commit -m "NutriCalc v1"
gh repo create nutricacl --public --push
```

### 2. Conecta ao Vercel
1. Vai a [vercel.com](https://vercel.com)
2. "Add New Project"
3. Importa o repositório do GitHub
4. Framework: **Other** (static HTML)
5. Root Directory: `.`
6. Clica "Deploy"

### 3. Deploy automático
Cada `git push` actualiza a app automaticamente.

```bash
git add .
git commit -m "update"
git push
```

## Stack
- HTML + CSS + JavaScript vanilla
- Zero dependências
- Deploy estático — sem build step
