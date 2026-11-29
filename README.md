# Pharmadroga

Página institucional da rede de drogarias Pharmadroga, para quem quer ver ofertas, formas de pagamento e lojas próximas.

🌐 **Site:** [https://pharmadroga.vercel.app/](https://pharmadroga.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/PharmaDroga](https://github.com/JorgeRamalho/PharmaDroga)

## Sobre

A Pharmadroga apresenta a marca de uma rede fictícia de drogarias. O site reúne a vitrine de produtos, o parcelamento em até 6x sem juros, o desconto no PIX e a busca de loja por CEP. Na mesma página está o guia visual da marca, com paleta, tipografia e impressão do guia.

## Funcionalidades

- Vitrine de ofertas com preço anterior, desconto e parcela em até 6x
- Busca de loja por CEP, com distância e link para o mapa (dados de demonstração)
- Calculadora de pagamento para cartões em até 6x sem juros e 5% de desconto no PIX
- Cadastro de newsletter com validação de e-mail
- Troca de idioma entre português e inglês
- Guia de identidade visual e impressão do guia de marca
- Modais de sobre, carreiras, sustentabilidade, ajuda, trocas e contato
- Menu no celular, rolagem suave, seção ativa na navegação e contadores animados

## Tecnologias

- HTML, CSS e JavaScript na página publicada (`index.html`, `src/styles/` e `js/main.js`)
- React 19 e TypeScript no código em `src/` (componentes, dados, traduções e scripts)
- Vite no servidor de desenvolvimento
- Node.js no script que gera a pasta `dist/`

## Como executar

```bash
git clone https://github.com/JorgeRamalho/PharmaDroga.git
cd PharmaDroga
npm install
npm run dev
```

O site abre em `http://localhost:5174` (porta definida em `vite.config.ts`).

O arquivo `index.html` também abre direto no navegador: os estilos e o JavaScript de `js/main.js` carregam sem compilação.

## Estrutura do projeto

Há documentação extra em [docs/](docs/README.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página do site |
| `js/main.js` | Interações da página em JavaScript |
| `src/` | Estilos, componentes React, dados e scripts em TypeScript |
| `api/` | Catálogo `products.json` usado pelo código em TypeScript |
| `docs/` | Auditoria, estrutura e plano de implementação |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
