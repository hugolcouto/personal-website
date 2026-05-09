# Guia de Utilização da Clean Architecture

Este guia explica como utilizar a estrutura de Clean Architecture implementada neste projeto.

## Estrutura Completa

```
src/
├── app/                    # Ponto de entrada da aplicação (Next.js App Router)
│   ├── components/         # Componentes de UI reutilizáveis
│   ├── layout.tsx          # Layout principal
│   ├── page.tsx            # Página inicial
│   └── globals.css         # Estilos globais
├── presentation/           # Camada de apresentação
│   ├── hooks/             # Hooks customizados
│   ├── context/           # Contextos React
│   └── store/             # Gerenciamento de estado (Redux, Zustand, etc.)
├── domain/                 # Camada de domínio (Regras de negócio)
│   ├── entities/          # Entidades de negócio
│   ├── interfaces/        # Interfaces e contratos
│   └── use-cases/         # Casos de uso (Use Cases)
├── data/                   # Camada de dados
│   ├── repositories/      # Implementações de repositórios
│   ├── models/            # Modelos de dados (DTOs)
│   └── api/               # Cliente de API / HTTP
├── lib/                    # Bibliotecas e utilitários compartilhados
├── services/               # Serviços da aplicação
└── utils/                  # Funções utilitárias
```

## Como Utilizar Cada Camada

### 1. Domain (Camada de Domínio)

**Onde:** `src/domain/`

**Para que serve:** Contém as regras de negócio, entidades e casos de uso.

**Exemplo de uso:**

```typescript
// src/domain/entities/user.entity.ts
export interface UserEntity {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// src/domain/interfaces/user.repository.interface.ts
export interface IUserRepository {
  findById(id: string): Promise<UserEntity | null>;
  save(user: UserEntity): Promise<UserEntity>;
}

// src/domain/use-cases/create-user.use-case.ts
import { UserEntity } from '../entities/user.entity';
import { IUserRepository } from '../interfaces/user.repository.interface';

export class CreateUserUseCase {
  constructor(private userRepository: IUserRepository) {}

  async execute(userData: { name: string; email: string }): Promise<UserEntity> {
    // Lógica de negócio aqui
    const user = new UserEntity({
      id: generateId(),
      name: userData.name,
      email: userData.email,
      createdAt: new Date(),
    });

    return this.userRepository.save(user);
  }
}
```

### 2. Data (Camada de Dados)

**Onde:** `src/data/`

**Para que serve:** Implementa o acesso a dados, APIs e persistência.

**Exemplo de uso:**

```typescript
// src/data/models/user.model.ts
export interface UserModel {
  id: string;
  name: string;
  email: string;
  created_at: string;
}

// src/data/api/user.api.ts
import axios from 'axios';

export class UserApi {
  private api = axios.create({ baseURL: '/api' });

  async fetchUser(id: string): Promise<UserModel> {
    const response = await this.api.get(`/users/${id}`);
    return response.data;
  }
}

// src/data/repositories/user.repository.ts
import { IUserRepository } from '../../domain/interfaces/user.repository.interface';
import { UserEntity } from '../../domain/entities/user.entity';
import { UserModel } from '../models/user.model';
import { UserApi } from '../api/user.api';

export class UserRepository implements IUserRepository {
  constructor(private userApi: UserApi) {}

  async findById(id: string): Promise<UserEntity | null> {
    try {
      const userModel = await this.userApi.fetchUser(id);
      return this.mapToEntity(userModel);
    } catch (error) {
      return null;
    }
  }

  async save(user: UserEntity): Promise<UserEntity> {
    // Implementação de salvamento
    return user;
  }

  private mapToEntity(model: UserModel): UserEntity {
    return new UserEntity({
      id: model.id,
      name: model.name,
      email: model.email,
      createdAt: new Date(model.created_at),
    });
  }
}
```

### 3. Presentation (Camada de Apresentação)

**Onde:** `src/presentation/`

**Para que serve:** Contém a interface do usuário, hooks e gerenciamento de estado.

**Exemplo de uso:**

```typescript
// src/presentation/hooks/use-user.ts
import { useState, useEffect } from 'react';
import { CreateUserUseCase } from '../../domain/use-cases/create-user.use-case';
import { UserRepository } from '../../data/repositories/user.repository';

export function useUser() {
  const [user, setUser] = useState<UserEntity | null>(null);
  const [loading, setLoading] = useState(false);

  const createUser = async (userData: { name: string; email: string }) => {
    setLoading(true);
    try {
      const userRepository = new UserRepository(new UserApi());
      const createUserUseCase = new CreateUserUseCase(userRepository);
      const newUser = await createUserUseCase.execute(userData);
      setUser(newUser);
    } catch (error) {
      console.error('Error creating user:', error);
    } finally {
      setLoading(false);
    }
  };

  return { user, loading, createUser };
}

// src/app/components/user-form.tsx
import { useUser } from '../../presentation/hooks/use-user';

export function UserForm() {
  const { createUser, loading } = useUser();
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await createUser({ name, email });
    setName('');
    setEmail('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Name"
      />
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <button type="submit" disabled={loading}>
        {loading ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

### 4. Lib e Utils

**Onde:** `src/lib/` e `src/utils/`

**Para que serve:** Funções utilitárias e bibliotecas compartilhadas.

**Exemplo de uso:**

```typescript
// src/utils/formatters.ts
export const formatDate = (date: Date): string => {
  return date.toLocaleDateString('pt-BR');
};

// src/lib/api-client.ts
import axios from 'axios';

export const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  timeout: 10000,
});
```

## Fluxo de Dados Completo

1. **UI Component** → Chama **Hook**
2. **Hook** → Executa **Use Case**
3. **Use Case** → Utiliza **Repository**
4. **Repository** → Chama **API/Database**
5. **API/Database** → Retorna dados
6. **Repository** → Mapeia para **Entity**
7. **Use Case** → Retorna **Entity**
8. **Hook** → Atualiza **State**
9. **UI Component** → Atualiza **UI**

## Diretrizes Importantes

### Regras de Importação

- ✅ **Domain** pode importar apenas de `domain` e `lib/utils`
- ✅ **Data** pode importar de `domain`, `data` e `lib/utils`
- ✅ **Presentation** pode importar de `domain`, `data`, `presentation`, `lib/utils`
- ❌ **Domain** NUNCA pode importar de `data`, `presentation`, `app`
- ❌ **Data** NUNCA pode importar de `presentation` ou `app`

### Boas Práticas

1. **Sempre comece pelo Domain**: Defina entidades e interfaces primeiro
2. **Use interfaces abstratas**: Defina contratos no Domain
3. **Implemente no Data**: Crie implementações concretas no Data
4. **Injete dependências**: Use injeção de dependência para conectar camadas
5. **Mapeie dados**: Use modelos (DTOs) para comunicação entre camadas

### Exemplo de Injeção de Dependência

```typescript
// src/app/page.tsx
import { UserForm } from './components/user-form';
import { UserApi } from '../data/api/user.api';
import { UserRepository } from '../data/repositories/user.repository';

// Em um contexto real, use um container de DI
const userApi = new UserApi();
const userRepository = new UserRepository(userApi);

// Passe as dependências para os componentes ou hooks
export default function HomePage() {
  return (
    <div>
      <h1>User Management</h1>
      <UserForm />
    </div>
  );
}
```

## Testes

A estrutura facilita testes unitários:

```typescript
// Teste de Use Case (puro, sem dependências externas)
import { CreateUserUseCase } from '../../domain/use-cases/create-user.use-case';
import { IUserRepository } from '../../domain/interfaces/user.repository.interface';

class MockUserRepository implements IUserRepository {
  async save(user: UserEntity): Promise<UserEntity> {
    return Promise.resolve(user);
  }
}

test('should create user', async () => {
  const mockRepository = new MockUserRepository();
  const useCase = new CreateUserUseCase(mockRepository);
  const user = await useCase.execute({ name: 'John', email: 'john@example.com' });
  
  expect(user.name).toBe('John');
  expect(user.email).toBe('john@example.com');
});
```

Esta estrutura garante alta coesão, baixo acoplamento e fácil manutenção do código.