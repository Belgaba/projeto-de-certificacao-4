# 📝 Criador de Posts - Simulador Social

## 📘 Sobre o Projeto

Este projeto é uma aplicação web que simula a criação de posts semelhante a redes sociais como Facebook e LinkedIn. O usuário pode criar posts com título e conteúdo, que são enviados para uma API externa e renderizados na página.

O projeto faz parte de um desafio de desenvolvimento front-end que trabalha a integração completa entre HTML, CSS e JavaScript, incluindo comunicação com APIs REST.

## 🎯 Objetivo

Criar uma página web interativa que:
- Permite ao usuário inserir um título e conteúdo
- Envia os dados para uma API externa via requisição POST
- Renderiza o post criado na própria página
- Simula o funcionamento de uma rede social real

## 🚀 Tecnologias Utilizadas

- **HTML5** - Estrutura semântica da página
- **CSS3** - Estilização e animações
- **JavaScript (Vanilla)** - Lógica e comunicação com API
- **JSONPlaceholder API** - API REST para testes e prototipação

## ✨ Funcionalidades

- ✅ Formulário com campos de título e conteúdo
- ✅ Validação de campos obrigatórios
- ✅ Requisição POST para API externa
- ✅ Renderização dinâmica do post criado
- ✅ Feedback visual durante o carregamento
- ✅ Limpeza automática do formulário após publicação
- ✅ Design responsivo e moderno
- ✅ Animações suaves

## 📋 Requisitos Técnicos Implementados

### HTML
- Form com inputs para entrada de dados
- Tags semânticas (`<main>`, `<section>`, `<article>`, `<header>`)
- Elementos identificados com IDs únicos
- Campos com atributos de acessibilidade

### JavaScript
- Seletores DOM para todos os elementos necessários
- Event listener de submit no formulário
- preventDefault para evitar comportamento padrão
- Objeto de dados estruturado conforme especificação:
```javascript
const data = {
    title: titulo.value,
    body: conteudo.value,
    userId: 1
}
```
- Fetch API com configurações corretas:
  - URL: `https://jsonplaceholder.typicode.com/posts`
  - Method: `POST`
  - Body: `JSON.stringify(data)`
  - Headers: `{"Content-type": "application/json; charset=UTF-8"}`

### CSS
- Reset básico com `box-sizing: border-box`
- Estilização moderna e responsiva
- Animações e transições suaves
- Design profissional e atrativo

## 🔧 Como Usar

1. **Clone ou baixe o projeto**
```bash
git clone [url-do-repositorio]
```

2. **Abra o arquivo HTML**
   - Basta abrir o arquivo `index.html` no seu navegador
   - Não é necessário servidor local

3. **Crie um post**
   - Digite um título no primeiro campo
   - Escreva o conteúdo no segundo campo
   - Clique em "Publicar Post"
   - Aguarde o processamento
   - Veja seu post renderizado abaixo do formulário

## 📁 Estrutura do Projeto

```
projeto-criador-posts/
│
├── index.html          # Arquivo principal com HTML, CSS e JS
└── README.md          # Documentação do projeto
```

## 🎨 Características do Design

- Gradiente moderno em roxo/azul
- Cards com sombras suaves
- Animações de transição
- Feedback visual de loading
- Layout responsivo para mobile
- Tipografia limpa e legível

## 🌐 API Utilizada

**JSONPlaceholder** - API REST gratuita para testes
- URL Base: `https://jsonplaceholder.typicode.com`
- Endpoint usado: `/posts`
- Método: POST
- Retorno: Objeto JSON com os dados enviados + ID gerado

## 📚 Aprendizados

Este projeto trabalha conceitos fundamentais de desenvolvimento web:

- Manipulação do DOM
- Eventos JavaScript
- Requisições HTTP assíncronas (Fetch API)
- Promises e async/await
- JSON e APIs REST
- Formulários HTML
- Validação de dados
- UX/UI básico

## 🔄 Fluxo de Funcionamento

1. Usuário preenche o formulário
2. Ao clicar em "Publicar", o evento submit é disparado
3. JavaScript previne o comportamento padrão do form
4. Dados são coletados e estruturados em um objeto
5. Requisição POST é enviada para a API
6. Loading é exibido durante o processamento
7. Resposta da API é recebida
8. Post é renderizado na página
9. Formulário é limpo automaticamente

## 🎯 Próximos Passos (Melhorias Futuras)

- [ ] Adicionar validação de caracteres mínimos
- [ ] Implementar edição de posts
- [ ] Adicionar funcionalidade de exclusão
- [ ] Criar lista de posts anteriores
- [ ] Adicionar preview antes de publicar
- [ ] Implementar contador de caracteres
- [ ] Adicionar suporte a imagens

## 👨‍💻 Desenvolvedor

Projeto desenvolvido como parte de um desafio de programação front-end.

## 📄 Licença

Este projeto é livre para uso educacional e pessoal.

---

⭐ Se este projeto foi útil para você, considere dar uma estrela!

💡 Sugestões e melhorias são sempre bem-vindas!