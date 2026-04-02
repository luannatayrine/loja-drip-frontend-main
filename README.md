# 🛍️ Digital Store

Uma aplicação web de e-commerce desenvolvida em React TypeScript com o objetivo de permitir que usuários visualizem, filtrem e explorem produtos de forma simples, rápida e intuitiva.

## 🚀 Quick Start

### Instalação

```bash
npm install
```

### Desenvolvimento

```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`

### Build

```bash
npm run build
```

### Preview do Build

```bash
npm run preview
```

## 📁 Estrutura do Projeto

```
src/
├── components/          # Componentes reutilizáveis
│   ├── Header.tsx       # Cabeçalho com logo, busca e ícones
│   ├── Footer.tsx       # Rodapé com links e informações
│   ├── Banner.tsx       # Banner promocional
│   ├── ProductCard.tsx  # Card individual de produto
│   ├── Layout.tsx       # Layout principal com Header e Footer
│   └── index.ts         # Exportações centralizadas
├── pages/               # Páginas da aplicação
│   └── Home.tsx         # Página inicial
├── services/            # Serviços e API calls
│   └── productService.ts# Serviço de produtos
├── hooks/               # Custom hooks (para futuro)
├── context/             # Context API (para futuro)
├── routes/              # Configuração de rotas
│   └── Routes.tsx       # Router setup
├── types/               # Definições de tipos TypeScript
│   └── Product.ts       # Interface de Produto
├── assets/              # Imagens e arquivos estáticos
├── styles/              # Estilos globais
├── App.tsx              # Componente principal
├── main.tsx             # Ponto de entrada
└── index.css            # Estilos globais (Tailwind)
```

## 🎯 Funcionalidades Implementadas (Fase 1)

✅ **Setup do Projeto**
- Vite + React + TypeScript
- Tailwind CSS para styling
- React Router para navegação
- Axios para API calls

✅ **Estrutura Base**
- Layout estratificado com Header, Footer e área principal
- Sistema de roteamento funcional
- Organização modular de componentes

✅ **Home Page**
- Banner promocional
- Exibição de categorias
- Grid de top produtos
- Seção de newsletter
- Skeleton loading para produtos

## 🔄 Próximos Passos (Roadmap)

### Fase 2: Listagem de Produtos
- [ ] Página de listagem completa `/produtos`
- [ ] Componentes de filtro por categoria e preço
- [ ] Componente de ordenação (preço, nome, popularidade)
- [ ] Paginação ou infinite scroll
- [ ] Página 404

### Fase 3: Detalhes do Produto
- [ ] Página de detalhe do produto `/produto/:id`
- [ ] Galeria de imagens
- [ ] Informações detalhadas
- [ ] Botões de ação (carrinho, wishlist)

### Fase 4: Funcionalidades Extras
- [ ] Context API para gerenciamento de estado global
- [ ] Carrinho de compras com persistência (localStorage)
- [ ] Sistema de autenticação/login
- [ ] Integração com backend (Supabase ou API REST)
- [ ] Dark mode
- [ ] Página de carrinho  
- [ ] Checkout
- [ ] Sistema de reviews/ratings

## 📊 Dados de Exemplo

O projeto usa dados mock no serviço de produtos com a seguinte estrutura:

```typescript
interface Product {
  id: number;
  name: string;
  price: number;
  category: string;
  image: string;
  description: string;
}
```

Categorias disponíveis:
- Tênis
- Eletrônicos
- Acessórios
- Roupas

## 🛠️ Tecnologias Utilizadas

- **React 19** - Biblioteca UI
- **TypeScript** - Type safety
- **Vite** - Build tool e dev server
- **React Router 7** - Roteamento
- **Tailwind CSS 4** - Styling utility-first
- **Axios** - HTTP client
- **PostCSS** - Processamento de CSS

## 🎨 Design System

### Cores
- **Primary**: Rosa (`#ec4899`)
- **Secondary**: Rosa claro (`#f472b6`)
- **Background**: Branco
- **Text**: Cinza escuro

### Componentes
- Todos os componentes são responsivos (mobile-first)
- Transitions e hover effects para melhor UX
- Skeleton loading para feedback visual

## 🔗 Serviços de API

O serviço `productService.ts` fornece:

```typescript
productService.getProducts(category?, minPrice?, maxPrice?)
productService.getProductById(id)
productService.getCategories()
```

Atualmente retorna dados mock com delay de 500ms para simular API.

## 📱 Responsividade

- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

Todos os componentes utilizam Tailwind's responsive utilities (`sm:`, `md:`, `lg:`).

## 🚦 ESLint e TypeScript

O projeto possui configuração de ESLint ativa. Para executar validação:

```bash
npm run lint
```

## 📝 Observações Técnicas

1. **Props Drilling**: Usar Context API quando necessário
2. **Performance**: Considerar lazy loading e code splitting para futuro
3. **State Management**: Pronto para Zustand ou Redux quando escalar
4. **Testing**: Adicionar testes unitários (Jest + React Testing Library)
5. **CI/CD**: Configurar GitHub Actions quando necessário

## 🐛 Debugging

- O Vite oferece hot module replacement (HMR) automático
- Abrir DevTools (F12) para inspecionar componentes React
- Console.log disponível para debugging

## 📦 Dependências Principais

```json
{
  "react": "^19.2.4",
  "react-dom": "^19.2.4",
  "react-router-dom": "^7.13.2",
  "axios": "^1.13.6"
}
```

DevDependencies incluem Vite, TypeScript, Tailwind CSS e ESLint.

## 🤝 Contribuindo

Este é um projeto educacional. Fique à vontade para explorar, modificar e estender a base.

## 📄 Licença

Projeto aberto para aprendizado.

---

**Desenvolvido com ❤️ usando React + TypeScript**
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
