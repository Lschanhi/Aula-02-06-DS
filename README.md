# Automação de testes E2E — Aula de Desenvolvimento de Sistemas

Exercício acadêmico de automação de testes de ponta a ponta com Playwright e TypeScript.

## Cenários

- Abrir uma matéria no ambiente de estudo WordPress.
- Testar o fluxo de comentário.
- Testar login e acesso ao painel administrativo em ambiente autorizado.

## Estrutura

- `tests/wordpress.spec.ts`: cenários de WordPress.
- `tests/example.spec.ts`: cenários de exemplo.
- `src/Auth.ts`: suporte à autenticação.
- `playwright.config.ts`: configuração dos testes.

## Executar localmente

```bash
git clone https://github.com/Lschanhi/Aula-02-06-DS.git
cd Aula-02-06-DS
npm ci
npx playwright install
npx playwright test --list
```

Revise os endereços e dados de teste antes de executar cenários que modificam estado. Use somente ambientes de teste sob sua autorização. Execute `npx playwright test` apenas após essa revisão.

Tecnologias: Node.js, TypeScript e Playwright.
