# 🎨 Rick and Morty Episode Explorer

A complete, production-ready GraphQL application featuring Apollo Client, Next.js, TypeScript, and Tailwind CSS. Browse through Rick and Morty episodes with beautiful UI, pagination controls, and seamless data fetching.

[![Next.js](https://img.shields.io/badge/Next.js-13+-black?style=flat&logo=next.js)](https://nextjs.org/)
[![Apollo Client](https://img.shields.io/badge/Apollo_Client-3.0+-311C87?style=flat&logo=apollo-graphql)](https://www.apollographql.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)](https://graphql.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.0+-38B2AC?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![React](https://img.shields.io/badge/React-18+-61DAFB?style=flat&logo=react)](https://reactjs.org/)

---

## 📋 Project Overview

This project represents **Level 2** of the GraphQL learning journey in the **ALX ProDev Frontend** curriculum. It builds upon the Apollo Client foundation from Level 1, implementing a complete, interactive web application with real-world features including data fetching, state management, pagination, and a beautiful responsive UI.

### 🎯 What You'll Experience

A fully-functional **Episode Explorer** featuring:
- 📺 Beautiful episode card display
- 🔄 Seamless pagination (Previous/Next)
- ⚡ Real-time data fetching with Apollo Client
- 🎨 Gradient UI with smooth animations
- 📱 Fully responsive design
- 🔍 TypeScript type safety throughout
- ⏳ Loading and error state handling

---

## 🚀 Key Features

### Apollo Client Integration
- **useQuery Hook**: Declarative data fetching in React
- **Automatic Caching**: Optimized performance with InMemoryCache
- **Refetching Logic**: Dynamic data updates on pagination
- **Loading States**: Built-in loading indicators
- **Error Handling**: Graceful error management

### React Hooks Implementation
- **useState**: Page state management
- **useEffect**: Side effect handling for refetching
- **useQuery**: GraphQL query execution
- **Custom State Logic**: Pagination controls

### TypeScript Type Safety
- **Interfaces**: Strongly-typed data structures
- **Type Guards**: Runtime type checking
- **Pick Utility**: Selective type extraction
- **Component Props**: Type-safe prop passing

### Modern UI/UX
- **Tailwind CSS**: Utility-first styling
- **Gradient Backgrounds**: Eye-catching color schemes
- **Hover Effects**: Interactive animations
- **Responsive Grid**: Adaptive layout system
- **Card Design**: Clean, modern components

---

## 📁 Project Structure

```
alx-rick-and-morty-app/
├── components/
│   └── common/
│       └── EpisodeCard.tsx     # Reusable episode card component
├── graphql/
│   ├── apolloClient.ts         # Apollo Client configuration
│   └── queries.ts              # GraphQL query definitions
├── interfaces/
│   └── index.ts                # TypeScript type definitions
├── pages/
│   ├── _app.tsx                # App wrapper with ApolloProvider
│   └── index.tsx               # Main page with episode list
├── styles/
│   └── globals.css             # Global styles with Tailwind
├── public/                     # Static assets
├── next.config.js              # Next.js configuration
├── tsconfig.json               # TypeScript configuration
├── tailwind.config.js          # Tailwind CSS configuration
├── package.json                # Dependencies and scripts
└── README.md                   # Project documentation
```

---

## 🛠️ Installation & Setup

### Prerequisites

- **Node.js** (v16 or later)
- **npm** or **yarn**
- Basic understanding of React, GraphQL, and TypeScript

### Step 1: Clone the Repository

```bash
git clone https://github.com/Dwaynemaster007/alx-graphql-0x02.git
cd alx-graphql-0x02/alx-rick-and-morty-app
```

### Step 2: Install Dependencies

```bash
npm install
```

**Key Dependencies:**
```json
{
  "@apollo/client": "^3.x",
  "graphql": "^16.x",
  "@types/graphql": "^14.x",
  "next": "^13.x",
  "react": "^18.x",
  "typescript": "^5.x",
  "tailwindcss": "^3.x"
}
```

### Step 3: Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Step 4: Build for Production

```bash
npm run build
npm start
```

---

## 📖 Implementation Details

### TypeScript Interfaces

**File:** `interfaces/index.ts`

```typescript
interface InfoProps {
  pages: number
  next: number
  prev: number
  count: number
}

export interface EpisodeProps {
  id: number
  name: string
  air_date: string
  episode: string
  info: InfoProps
}

export type EpisodeCardProps = Pick<EpisodeProps, 'id' | 'name' | 'air_date' | 'episode'>
```

**Key Concepts:**
- **InfoProps**: Pagination metadata interface
- **EpisodeProps**: Complete episode data structure
- **EpisodeCardProps**: Selective type using Pick utility
- **Type Safety**: Compile-time error prevention

---

### Episode Card Component

**File:** `components/common/EpisodeCard.tsx`

```typescript
import { EpisodeCardProps } from "@/interfaces";

const EpisodeCard = ({ id, name, air_date, episode }: EpisodeCardProps) => {
  return (
    <div key={id} className="bg-white cursor-pointer shadow-md rounded-lg p-4 m-4 transition-transform duration-200 hover:scale-105">
      <div className="flex justify-between items-center">
        <h2 className="text-xl font-semibold text-gray-800">{name}</h2>
        <span className="border px-2 text-xs rounded-full bg-blue-600 text-white flex items-center">
          {episode}
        </span>
      </div>
      <p className="text-gray-600">{air_date}</p>
    </div>
  );
};

export default EpisodeCard;
```

**Features:**
- **Reusable Component**: Clean, modular design
- **Type-Safe Props**: Uses EpisodeCardProps interface
- **Hover Animation**: Scale transform on hover
- **Responsive Design**: Adapts to screen sizes
- **Episode Badge**: Visual episode identifier

---

### Main Page Implementation

**File:** `pages/index.tsx`

```typescript
import { useQuery } from "@apollo/client"
import { GET_EPISODES } from "@/graphql/queries"
import { EpisodeProps } from "@/interfaces"
import EpisodeCard from "@/components/common/EpisodeCard"
import { useEffect, useState } from "react"

const Home: React.FC = () => {
  const [page, setPage] = useState<number>(1)
  const { loading, error, data, refetch } = useQuery(GET_EPISODES, {
    variables: { page: page }
  })

  useEffect(() => {
    refetch()
  }, [page, refetch])

  if (loading) return <h1>Loading...</h1>
  if (error) return <h1>Error</h1>

  const results = data?.episodes.results
  const info = data?.episodes.info

  return (
    <div className="min-h-screen flex flex-col bg-gradient-to-b from-[#A3D5E0] to-[#F4F4F4] text-gray-800">
      {/* Header */}
      <header className="bg-[#4CA1AF] text-white py-6 text-center shadow-md">
        <h1 className="text-4xl font-bold tracking-wide">Rick and Morty Episodes</h1>
        <p className="mt-2 text-lg italic">Explore the multiverse of adventures!</p>
      </header>

      {/* Main Content */}
      <main className="flex-grow p-6">
        <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
          {results && results.map(({ id, name, air_date, episode }: EpisodeProps, key: number) => (
            <EpisodeCard
              id={id}
              name={name}
              air_date={air_date}
              episode={episode}
              key={key}
            />
          ))}
        </div>

        {/* Pagination Buttons */}
        <div className="flex justify-between mt-6">
          <button 
            onClick={() => setPage(prev => prev > 1 ? prev - 1 : 1)}
            className="bg-[#45B69C] text-white font-semibold py-2 px-6 rounded-lg shadow-lg hover:bg-[#3D9B80] transition duration-200 transform hover:scale-105">
            Previous
          </button>
          <button 
            onClick={() => setPage(prev => prev < info.pages ? prev + 1 : prev)}
            className="bg-[#45B69C] text-white font-semibold py-2 px-6 rounded-lg shadow-lg hover:bg-[#3D9B80] transition duration-200 transform hover:scale-105">
            Next
          </button>
        </div>
      </main>

      {/* Footer */}
      <footer className="bg-[#4CA1AF] text-white py-4 text-center shadow-md">
        <p>&copy; 2024 Rick and Morty Fan Page</p>
      </footer>
    </div>
  )
}

export default Home
```

**Key Implementation Details:**

1. **State Management**
   ```typescript
   const [page, setPage] = useState<number>(1)
   ```
   - Manages current page number
   - Type-safe with TypeScript

2. **GraphQL Query Execution**
   ```typescript
   const { loading, error, data, refetch } = useQuery(GET_EPISODES, {
     variables: { page: page }
   })
   ```
   - Automatic loading states
   - Error handling
   - Data fetching with variables
   - Refetch capability

3. **Side Effect Management**
   ```typescript
   useEffect(() => {
     refetch()
   }, [page, refetch])
   ```
   - Refetches data when page changes
   - Dependency array ensures proper updates

4. **Conditional Rendering**
   ```typescript
   if (loading) return <h1>Loading...</h1>
   if (error) return <h1>Error</h1>
   ```
   - Handles loading states
   - Displays error messages

5. **Pagination Logic**
   ```typescript
   // Previous button
   onClick={() => setPage(prev => prev > 1 ? prev - 1 : 1)}
   
   // Next button
   onClick={() => setPage(prev => prev < info.pages ? prev + 1 : prev)}
   ```
   - Prevents going below page 1
   - Stops at maximum pages
   - Functional state updates

---

## 🎨 UI/UX Design

### Color Scheme

```css
Primary Gradient: from-[#A3D5E0] to-[#F4F4F4]
Header/Footer: #4CA1AF
Buttons: #45B69C (hover: #3D9B80)
Episode Badge: #3B82F6 (blue-600)
Text: gray-800, gray-600
```

### Responsive Grid

```css
grid-cols-1           /* Mobile */
sm:grid-cols-2        /* Small tablets */
md:grid-cols-3        /* Tablets */
lg:grid-cols-4        /* Desktop */
```

### Animations

- **Hover Scale**: `transform hover:scale-105`
- **Transition Duration**: `duration-200`
- **Shadow Effects**: `shadow-md`, `shadow-lg`

---

## 🔧 Available Scripts

```bash
# Development server
npm run dev

# Production build
npm run build

# Start production server
npm start

# Linting
npm run lint

# Type checking
npm run type-check
```

---

## 📚 Key React Hooks Explained

### useState Hook
```typescript
const [page, setPage] = useState<number>(1)
```
- Manages component state
- Type-safe with TypeScript
- Triggers re-render on update

### useEffect Hook
```typescript
useEffect(() => {
  refetch()
}, [page, refetch])
```
- Handles side effects
- Runs after render
- Dependency array controls execution

### useQuery Hook (Apollo)
```typescript
const { loading, error, data, refetch } = useQuery(GET_EPISODES, {
  variables: { page: page }
})
```
- Executes GraphQL queries
- Returns loading, error, data states
- Provides refetch function
- Automatic caching

---

## 🎯 GraphQL Query

**File:** `graphql/queries.ts`

```typescript
export const GET_EPISODES = gql`
  query getEpisodes($page: Int, $filter: FilterEpisode) {
    episodes(page: $page, filter: $filter) {
      info {
        pages
        next
        prev
        count
      }
      results {
        id
        name
        air_date
        episode
      }
    }
  }
`;
```

**Query Features:**
- **Variables**: Dynamic page and filter parameters
- **Pagination Info**: Total pages and navigation data
- **Episode Data**: Essential fields only (no over-fetching)
- **Type Safety**: Works with TypeScript interfaces

---

## 🧪 Testing Checklist

### Functionality
- [ ] Episodes load on initial page render
- [ ] Loading state displays during fetch
- [ ] Error state handles API failures
- [ ] Previous button works correctly
- [ ] Next button works correctly
- [ ] Pagination boundaries are respected
- [ ] Data refetches on page change

### UI/UX
- [ ] Responsive grid adapts to screen sizes
- [ ] Hover effects work on cards and buttons
- [ ] Gradient background displays correctly
- [ ] Typography is readable
- [ ] Footer stays at bottom
- [ ] Header is properly positioned

### TypeScript
- [ ] No compilation errors
- [ ] All props are properly typed
- [ ] Interfaces match data structure
- [ ] Type inference works correctly

### Performance
- [ ] Page transitions are smooth
- [ ] Apollo cache is utilized
- [ ] No unnecessary re-renders
- [ ] Images/data load efficiently

---

## 🐛 Troubleshooting

### Episodes Not Displaying

```typescript
// Check data structure in console
console.log(data?.episodes.results)

// Verify query variables
console.log({ page })
```

### Pagination Not Working

```typescript
// Ensure info object exists
console.log(data?.episodes.info)

// Check page state updates
console.log('Current page:', page)
```

### TypeScript Errors

```bash
# Clear cache and rebuild
rm -rf .next node_modules
npm install
npm run dev
```

### Styling Issues

```bash
# Rebuild Tailwind
npx tailwindcss -i ./styles/globals.css -o ./styles/output.css

# Check Tailwind config
cat tailwind.config.js
```

---

## 🎓 Learning Outcomes

By completing this project, you've learned:

### GraphQL Mastery
- ✅ Writing efficient GraphQL queries
- ✅ Using query variables for dynamic data
- ✅ Understanding pagination patterns
- ✅ Avoiding over-fetching with field selection

### Apollo Client Proficiency
- ✅ Configuring Apollo Client
- ✅ Using useQuery hook effectively
- ✅ Managing loading and error states
- ✅ Implementing refetch logic
- ✅ Leveraging InMemoryCache

### React Best Practices
- ✅ Component composition and reusability
- ✅ State management with hooks
- ✅ Side effect handling with useEffect
- ✅ Conditional rendering patterns
- ✅ Event handling and callbacks

### TypeScript Integration
- ✅ Defining interfaces for data structures
- ✅ Type-safe component props
- ✅ Using utility types (Pick)
- ✅ Type inference and checking

### Modern UI Development
- ✅ Tailwind CSS utility classes
- ✅ Responsive grid layouts
- ✅ Gradient backgrounds
- ✅ Hover animations
- ✅ Compo