# 🗄️ Estrutura Firestore - Setteone CRM

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Estrutura de Coleções](#estrutura-de-coleções)
- [Multi-Tenancy](#multi-tenancy)
- [Coleções Detalhadas](#coleções-detalhadas)
- [Regras de Segurança](#regras-de-segurança)
- [Índices Recomendados](#índices-recomendados)
- [Exemplos de Queries](#exemplos-de-queries)

---

## 🎯 Visão Geral

O Firestore do **Setteone CRM** utiliza uma arquitetura **multi-tenant** que garante:

- ✅ **Isolamento completo** entre diferentes empresas (tenants)
- ✅ **Escalabilidade** independente por tenant
- ✅ **Segurança** através de regras por tenant
- ✅ **Performance** otimizada (sem filtros por tenantId)

### Princípios

1. **Dados por tenant são isolados** em subcoleções sob `tenants/{tenantId}/`
2. **Dados globais do usuário** ficam em `users/{userId}`
3. **Dados do sistema** ficam em `system/`
4. **Dados compartilhados** (opcional) ficam em `shared/`

---

## 📁 Estrutura de Coleções

```
firestore/
├── users/                              # 👤 Usuários Globais
│   └── {userId}/                       # UID do Firebase Auth
│       ├── email: string
│       ├── tenantId: string            # Referência ao tenant
│       ├── odooId: number              # ID no sistema Odoo
│       ├── role: string                # "seller", "supervisor", "admin"
│       ├── salerIds: number[]          # (supervisor) IDs dos vendedores
│       ├── active: boolean
│       ├── createdAt: timestamp
│       └── updatedAt: timestamp
│
├── tenants/                            # 🏢 Dados por Tenant
│   └── {tenantId}/
│       │
│       ├── sale_order/                 # Pedidos de Venda
│       │   └── {orderId}/
│       │       ├── name: string        # Ex: "SO-12345"
│       │       ├── partner_id: number
│       │       ├── partner_name: string
│       │       ├── user_id: number     # Vendedor
│       │       ├── state: string       # "draft", "sale", "done", etc.
│       │       ├── date_order: timestamp
│       │       ├── amount_total: number
│       │       ├── order_line: array
│       │       └── ...
│       │
│       ├── product_product/            # Produtos
│       │   └── {productId}/
│       │       ├── name: string
│       │       ├── list_price: number
│       │       ├── standard_price: number
│       │       ├── active: boolean
│       │       ├── categ_id: number
│       │       └── ...
│       │
│       ├── res_partner/                # Clientes/Parceiros
│       │   └── {partnerId}/
│       │       ├── name: string
│       │       ├── email: string
│       │       ├── phone: string
│       │       ├── vat: string         # CNPJ/CPF
│       │       ├── street: string
│       │       ├── city: string
│       │       ├── state: string
│       │       ├── country: string
│       │       ├── customer: boolean
│       │       ├── supplier: boolean
│       │       └── ...
│       │
│       ├── expense/                    # Despesas
│       │   └── {expenseId}/
│       │       ├── name: string
│       │       ├── description: string
│       │       ├── amount: number
│       │       ├── date: timestamp
│       │       ├── employee_id: number
│       │       ├── category_id: number
│       │       ├── state: string       # "draft", "submitted", "approved"
│       │       ├── receipt_url: string # URL da foto do recibo
│       │       └── ...
│       │
│       ├── expense_sheet/              # Folhas de Despesa
│       │   └── {sheetId}/
│       │       ├── name: string
│       │       ├── employee_id: number
│       │       ├── date_start: timestamp
│       │       ├── date_end: timestamp
│       │       ├── total_amount: number
│       │       ├── state: string
│       │       ├── expense_ids: array
│       │       └── ...
│       │
│       ├── payment_term/               # Condições de Pagamento
│       │   └── {termId}/
│       │       ├── name: string        # Ex: "30/60 dias"
│       │       ├── active: boolean
│       │       ├── note: string
│       │       └── ...
│       │
│       └── configuration/              # Configurações do Tenant
│           └── general/
│               ├── company_name: string
│               ├── currency: string
│               ├── timezone: string
│               └── ...
│
├── system/                             # ⚙️ Dados do Sistema
│   │
│   ├── tenants/                        # Cadastro de Tenants
│   │   └── items/
│   │       └── {tenantId}/
│   │           ├── name: string
│   │           ├── status: string      # "active", "suspended", "trial"
│   │           ├── plan: string        # "basic", "pro", "enterprise"
│   │           ├── createdAt: timestamp
│   │           ├── expiresAt: timestamp
│   │           └── ...
│   │
│   ├── plans/                          # Planos de Assinatura
│   │   └── items/
│   │       └── {planId}/
│   │           ├── name: string
│   │           ├── price: number
│   │           ├── features: array
│   │           └── ...
│   │
│   └── features/                       # Features Disponíveis
│       └── items/
│           └── {featureId}/
│               ├── name: string
│               ├── key: string         # "crm", "sales", "expenses"
│               ├── enabled: boolean
│               └── ...
│
└── shared/                             # 🌍 Dados Compartilhados (Opcional)
    │
    ├── geographic/                     # Dados Geográficos
    │   └── items/
    │       └── {id}/
    │           ├── country: string
    │           ├── state: string
    │           ├── city: string
    │           └── zipCode: string
    │
    └── banks/                          # Lista de Bancos
        └── items/
            └── {bankId}/
                ├── code: string        # "001", "237", etc.
                ├── name: string
                └── ...
```

---

## 🏢 Multi-Tenancy

### Conceito

Cada **tenant** (empresa/organização) possui seus dados completamente isolados sob `tenants/{tenantId}/`.

### Fluxo de Resolução de Tenant

```
1. Usuário faz login
   └─> Firebase Authentication (email/password)

2. Busca dados do usuário
   └─> Firestore: /users/{userId}

3. Obtém tenantId
   └─> Campo: tenantId

4. Valida tenant
   └─> Firestore: /system/tenants/items/{tenantId}
   └─> Verifica status: "active"

5. Configura contexto
   └─> TenantCubit.setTenant(tenantId)
   └─> FirestoreService(tenantId)

6. Acessa dados isolados
   └─> Todas queries automaticamente filtradas por tenant
```

### Diagrama de Relacionamento

```
┌─────────────────────┐
│  Firebase Auth      │
│  UID: abc123        │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  /users/abc123      │
│  tenantId: tenant1  │◄──────┐
│  odooId: 42         │       │
│  role: seller       │       │
└─────────────────────┘       │
                              │
           ┌──────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  /system/tenants/items/tenant1          │
│  name: "Acme Corp"                      │
│  status: "active"                       │
└─────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  /tenants/tenant1/                      │
│    ├── sale_order/                      │
│    ├── product_product/                 │
│    ├── res_partner/                     │
│    └── expense/                         │
└─────────────────────────────────────────┘
```

---

## 📚 Coleções Detalhadas

### 👤 Users (Global)

**Path**: `/users/{userId}`

```typescript
{
  email: "vendedor@acme.com",
  tenantId: "tenant123",           // CRÍTICO: vincula ao tenant
  odooId: 42,                       // ID no Odoo ERP
  role: "seller",                   // "seller" | "supervisor" | "admin"
  salerIds: [42, 43],               // Apenas para supervisores
  active: true,
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

**Índices necessários:**

- `tenantId` (ascending)
- `email` (ascending)

---

### 💰 Sale Orders

**Path**: `/tenants/{tenantId}/sale_order/{orderId}`

```typescript
{
  name: "SO-12345",
  partner_id: 123,
  partner_name: "Cliente XYZ",
  user_id: 42,                      // Vendedor (odooId)
  state: "draft",                   // "draft" | "sale" | "done" | "cancel"
  date_order: Timestamp,
  validity_date: Timestamp,
  amount_untaxed: 1000.00,
  amount_tax: 180.00,
  amount_total: 1180.00,
  payment_term_id: 1,
  payment_term_name: "30 dias",
  note: "Observações do pedido",
  order_line: [
    {
      product_id: 456,
      product_name: "Produto A",
      product_uom_qty: 10,
      price_unit: 100.00,
      price_subtotal: 1000.00,
      tax: 18.00
    }
  ],
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

**Estados possíveis:**

- `draft`: Cotação em rascunho
- `sent`: Cotação enviada ao cliente
- `sale`: Pedido confirmado
- `done`: Pedido concluído
- `cancel`: Pedido cancelado

**Índices necessários:**

- Composite: `state` (asc) + `user_id` (asc) + `date_order` (desc)
- Composite: `partner_id` (asc) + `date_order` (desc)
- Single: `name` (asc)
- Single: `partner_name` (asc)

---

### 📦 Products

**Path**: `/tenants/{tenantId}/product_product/{productId}`

```typescript
{
  name: "Produto Premium",
  default_code: "PROD-001",        // SKU
  list_price: 150.00,              // Preço de venda
  standard_price: 100.00,          // Custo
  active: true,
  categ_id: 10,
  categ_name: "Eletrônicos",
  type: "product",                 // "product" | "service"
  uom_name: "Unidade",
  description: "Descrição detalhada",
  image_url: "https://...",
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

**Índices necessários:**

- Single: `name` (asc)
- Single: `default_code` (asc)
- Composite: `active` (asc) + `name` (asc)

---

### 👥 Partners (Clientes/Fornecedores)

**Path**: `/tenants/{tenantId}/res_partner/{partnerId}`

```typescript
{
  name: "Acme Corporation",
  email: "contato@acme.com",
  phone: "+55 11 98765-4321",
  mobile: "+55 11 91234-5678",
  vat: "12.345.678/0001-90",       // CNPJ/CPF
  street: "Rua das Flores, 123",
  street2: "Sala 45",
  city: "São Paulo",
  state: "SP",
  zip: "01234-567",
  country: "Brasil",
  customer: true,                   // É cliente?
  supplier: false,                  // É fornecedor?
  active: true,
  comment: "Cliente VIP",
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

**Índices necessários:**

- Single: `name` (asc)
- Single: `vat` (asc)
- Composite: `customer` (asc) + `name` (asc)

---

### 💵 Expenses

**Path**: `/tenants/{tenantId}/expense/{expenseId}`

```typescript
{
  name: "Taxi - Reunião Cliente",
  description: "Deslocamento para reunião",
  amount: 45.00,
  date: Timestamp,
  employee_id: 42,
  employee_name: "João Silva",
  category_id: 5,
  category_name: "Transporte",
  state: "draft",                   // "draft" | "submitted" | "approved" | "refused"
  receipt_url: "https://storage.../receipt.jpg",
  payment_method: "credit_card",
  reference: "NF-12345",
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

**Estados possíveis:**

- `draft`: Rascunho
- `submitted`: Enviado para aprovação
- `approved`: Aprovado
- `refused`: Recusado

**Índices necessários:**

- Composite: `employee_id` (asc) + `date` (desc)
- Composite: `state` (asc) + `date` (desc)

---

### 📄 Expense Sheets

**Path**: `/tenants/{tenantId}/expense_sheet/{sheetId}`

```typescript
{
  name: "Despesas Janeiro/2024",
  employee_id: 42,
  employee_name: "João Silva",
  date_start: Timestamp,
  date_end: Timestamp,
  total_amount: 450.00,
  state: "draft",
  expense_ids: [                    // Array de IDs das despesas
    "expense_1",
    "expense_2",
    "expense_3"
  ],
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

---

### 💳 Payment Terms

**Path**: `/tenants/{tenantId}/payment_term/{termId}`

```typescript
{
  name: "30/60 dias",
  active: true,
  note: "Pagamento em duas parcelas",
  line_ids: [
    {
      value: "percent",
      value_amount: 50.0,
      days: 30
    },
    {
      value: "percent",
      value_amount: 50.0,
      days: 60
    }
  ],
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

---

## 🔐 Regras de Segurança

### Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // ==================== FUNÇÕES AUXILIARES ====================

    /// Verifica se o usuário está autenticado
    function isAuthenticated() {
      return request.auth != null;
    }

    /// Obtém dados do usuário da coleção users
    function getUserData() {
      return get(/databases/$(database)/documents/users/$(request.auth.uid)).data;
    }

    /// Verifica se o usuário pertence ao tenant
    function belongsToTenant(tenantId) {
      return isAuthenticated() && getUserData().tenantId == tenantId;
    }

    /// Verifica se o usuário é admin
    function isAdmin() {
      return isAuthenticated() && getUserData().role == 'admin';
    }

    /// Verifica se o usuário é supervisor
    function isSupervisor() {
      return isAuthenticated() && getUserData().role == 'supervisor';
    }

    /// Verifica se o usuário é o próprio ou supervisor
    function canAccessUserData(userId) {
      let userData = getUserData();
      return request.auth.uid == userId ||
             userData.role == 'supervisor' ||
             userData.role == 'admin';
    }

    // ==================== USERS (COLEÇÃO GLOBAL) ====================

    match /users/{userId} {
      // Leitura: apenas o próprio usuário ou admin
      allow read: if isAuthenticated() &&
                     (request.auth.uid == userId || isAdmin());

      // Escrita: apenas admin (criação via backend)
      allow write: if isAdmin();
    }

    // ==================== TENANT DATA ====================

    match /tenants/{tenantId}/{document=**} {
      // Leitura e escrita: apenas usuários do tenant
      allow read, write: if belongsToTenant(tenantId);
    }

    // ==================== SALE ORDERS (REGRAS ESPECÍFICAS) ====================

    match /tenants/{tenantId}/sale_order/{orderId} {
      // Leitura: todos do tenant
      allow read: if belongsToTenant(tenantId);

      // Criação: todos do tenant
      allow create: if belongsToTenant(tenantId) &&
                       request.resource.data.user_id == getUserData().odooId;

      // Atualização: apenas o vendedor ou supervisor
      allow update: if belongsToTenant(tenantId) &&
                       (resource.data.user_id == getUserData().odooId ||
                        isSupervisor() ||
                        isAdmin());

      // Deleção: apenas admin
      allow delete: if belongsToTenant(tenantId) && isAdmin();
    }

    // ==================== EXPENSES (REGRAS ESPECÍFICAS) ====================

    match /tenants/{tenantId}/expense/{expenseId} {
      // Leitura: todos do tenant
      allow read: if belongsToTenant(tenantId);

      // Criação: todos do tenant
      allow create: if belongsToTenant(tenantId) &&
                       request.resource.data.employee_id == getUserData().odooId;

      // Atualização: apenas o dono ou supervisor
      allow update: if belongsToTenant(tenantId) &&
                       (resource.data.employee_id == getUserData().odooId ||
                        isSupervisor() ||
                        isAdmin());

      // Deleção: apenas o dono (se draft) ou admin
      allow delete: if belongsToTenant(tenantId) &&
                       ((resource.data.employee_id == getUserData().odooId &&
                         resource.data.state == 'draft') ||
                        isAdmin());
    }

    // ==================== SYSTEM DATA ====================

    match /system/{document=**} {
      // Leitura: todos autenticados
      allow read: if isAuthenticated();

      // Escrita: apenas admin
      allow write: if isAdmin();
    }

    // ==================== SHARED DATA ====================

    match /shared/{document=**} {
      // Leitura: todos autenticados
      allow read: if isAuthenticated();

      // Escrita: apenas admin
      allow write: if isAdmin();
    }
  }
}
```

---

## 📊 Índices Recomendados

### Sale Orders

```
Collection: tenants/{tenantId}/sale_order

1. state (Ascending) + user_id (Ascending) + date_order (Descending)
   - Uso: Filtrar pedidos por estado e vendedor, ordenados por data

2. partner_id (Ascending) + date_order (Descending)
   - Uso: Histórico de pedidos de um cliente

3. name (Ascending)
   - Uso: Busca por nome/número do pedido

4. partner_name (Ascending)
   - Uso: Busca por nome do cliente
```

### Products

```
Collection: tenants/{tenantId}/product_product

1. active (Ascending) + name (Ascending)
   - Uso: Listar produtos ativos ordenados

2. default_code (Ascending)
   - Uso: Busca por SKU
```

### Partners

```
Collection: tenants/{tenantId}/res_partner

1. customer (Ascending) + name (Ascending)
   - Uso: Listar apenas clientes

2. vat (Ascending)
   - Uso: Busca por CNPJ/CPF
```

### Expenses

```
Collection: tenants/{tenantId}/expense

1. employee_id (Ascending) + date (Descending)
   - Uso: Histórico de despesas por funcionário

2. state (Ascending) + date (Descending)
   - Uso: Despesas por status
```

---

## 🔍 Exemplos de Queries

### 1. Buscar Pedidos de um Vendedor

```dart
final snapshot = await FirebaseFirestore.instance
    .collection('tenants')
    .doc(tenantId)
    .collection('sale_order')
    .where('user_id', isEqualTo: sellerId)
    .where('state', whereIn: ['sale', 'done'])
    .orderBy('date_order', descending: true)
    .limit(20)
    .get();
```

### 2. Buscar Produtos Ativos

```dart
final snapshot = await FirebaseFirestore.instance
    .collection('tenants')
    .doc(tenantId)
    .collection('product_product')
    .where('active', isEqualTo: true)
    .orderBy('name')
    .get();
```

### 3. Buscar Cliente por CNPJ

```dart
final snapshot = await FirebaseFirestore.instance
    .collection('tenants')
    .doc(tenantId)
    .collection('res_partner')
    .where('vat', isEqualTo: cnpj)
    .limit(1)
    .get();
```

### 4. Buscar Despesas Pendentes

```dart
final snapshot = await FirebaseFirestore.instance
    .collection('tenants')
    .doc(tenantId)
    .collection('expense')
    .where('state', isEqualTo: 'draft')
    .where('employee_id', isEqualTo: employeeId)
    .orderBy('date', descending: true)
    .get();
```

### 5. Paginação (Infinite Scroll)

```dart
// Primeira página
Query query = FirebaseFirestore.instance
    .collection('tenants')
    .doc(tenantId)
    .collection('sale_order')
    .where('state', isEqualTo: 'sale')
    .orderBy('date_order', descending: true)
    .limit(20);

final firstPage = await query.get();

// Próxima página
if (firstPage.docs.isNotEmpty) {
  final lastDoc = firstPage.docs.last;

  final nextPage = await query
      .startAfterDocument(lastDoc)
      .get();
}
```

### 6. Busca por Termo (Name Search)

```dart
// Firestore não tem full-text search, então usamos >= e <=
final searchTerm = 'PRODUTO'.toUpperCase();

final snapshot = await FirebaseFirestore.instance
    .collection('tenants')
    .doc(tenantId)
    .collection('product_product')
    .where('name', isGreaterThanOrEqualTo: searchTerm)
    .where('name', isLessThanOrEqualTo: '$searchTerm\uf8ff')
    .limit(20)
    .get();
```

---

## 🚀 Melhores Práticas

### 1. Sempre use Índices

Crie índices compostos para todas as queries complexas. O Firestore irá sugerir índices quando uma query falhar.

### 2. Limite Resultados

Sempre use `.limit()` para evitar leitura excessiva de documentos.

```dart
// ✅ BOM
.limit(20)

// ❌ EVITAR
.get() // Sem limite
```

### 3. Paginação

Use `startAfterDocument()` para paginação eficiente.

```dart
// ✅ BOM
query.startAfterDocument(lastDocument).limit(20)

// ❌ EVITAR
query.skip(20).limit(20) // skip() não existe no Firestore
```

### 4. Denormalização Estratégica

Duplique dados quando necessário para evitar múltiplas leituras:

```typescript
// Sale Order inclui dados do parceiro
{
  partner_id: 123,
  partner_name: "Cliente XYZ",  // ✅ Denormalizado
  partner_email: "...",          // ✅ Denormalizado
}
```

### 5. Timestamps

Sempre use `FieldValue.serverTimestamp()` para garantir consistência:

```dart
{
  'createdAt': FieldValue.serverTimestamp(),
  'updatedAt': FieldValue.serverTimestamp(),
}
```

### 6. Batch Operations

Para múltiplas escritas, use `WriteBatch`:

```dart
final batch = FirebaseFirestore.instance.batch();

batch.update(docRef1, data1);
batch.update(docRef2, data2);
batch.delete(docRef3);

await batch.commit();
```

---

## 🔄 Migrações

### Adicionar Novo Campo

```dart
// Use batch para atualizar todos os documentos
final snapshot = await collection.get();
final batch = FirebaseFirestore.instance.batch();

for (final doc in snapshot.docs) {
  batch.update(doc.reference, {
    'newField': defaultValue,
  });
}

await batch.commit();
```

### Renomear Campo

```dart
for (final doc in snapshot.docs) {
  final data = doc.data();

  batch.update(doc.reference, {
    'newFieldName': data['oldFieldName'],
    'oldFieldName': FieldValue.delete(),
  });
}

await batch.commit();
```

---

## 📚 Referências

- [Firestore Data Model](https://firebase.google.com/docs/firestore/data-model)
- [Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
- [Indexing Best Practices](https://firebase.google.com/docs/firestore/query-data/indexing)
- [Multi-tenancy Solutions](https://firebase.google.com/docs/firestore/solutions/multi-tenancy)

---

**Última atualização**: Novembro 2025
