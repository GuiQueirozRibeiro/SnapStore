# 🏗️ Arquitetura - Setteone CRM

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Princípios de Design](#princípios-de-design)
- [Estrutura de Camadas](#estrutura-de-camadas)
- [Fluxo de Dados](#fluxo-de-dados)
- [Multi-Tenancy](#multi-tenancy)
- [State Management](#state-management)
- [Dependency Injection](#dependency-injection)
- [Estrutura de Features](#estrutura-de-features)
- [Padrões de Código](#padrões-de-código)

---

## 🎯 Visão Geral

O **Setteone CRM** implementa uma arquitetura híbrida que combina:

- ✅ **Clean Architecture** (separação de camadas)
- ✅ **MVVM Pattern** (Model-View-ViewModel)
- ✅ **Multi-Tenancy** (isolamento de dados por tenant)
- ✅ **Modular Architecture** (features independentes)

### Por que essa arquitetura?

1. **Testabilidade**: Cada camada pode ser testada isoladamente
2. **Manutenibilidade**: Código organizado e fácil de encontrar
3. **Escalabilidade**: Novas features não afetam existentes
4. **Reutilização**: Core package reutilizável em outros projetos
5. **Separação de Concerns**: Cada camada tem uma responsabilidade única

---

## 🧩 Princípios de Design

### SOLID

#### **S - Single Responsibility Principle**

Cada classe tem apenas uma razão para mudar.

```dart
// ❌ ERRADO
class UserRepository {
  Future<User> getUser() { }
  Future<void> sendEmail() { }  // Responsabilidade extra!
}

// ✅ CORRETO
class UserRepository {
  Future<User> getUser() { }
}

class EmailService {
  Future<void> sendEmail() { }
}
```

#### **O - Open/Closed Principle**

Aberto para extensão, fechado para modificação.

```dart
// Use interfaces e herança
abstract interface class IRepository {
  Future<List<Entity>> getAll();
}

class FirestoreRepository implements IRepository { }
class ApiRepository implements IRepository { }
```

#### **L - Liskov Substitution Principle**

Subtipos devem ser substituíveis por seus tipos base.

```dart
// Qualquer IRepository pode ser usado sem quebrar
void loadData(IRepository repository) {
  final data = await repository.getAll();
}
```

#### **I - Interface Segregation Principle**

Interfaces específicas são melhores que interfaces gerais.

```dart
// ❌ Interface muito grande
abstract interface class ICrudRepository {
  Future<void> create();
  Future<void> read();
  Future<void> update();
  Future<void> delete();
}

// ✅ Interfaces segregadas
abstract interface class IReadRepository {
  Future<Entity> read();
}

abstract interface class IWriteRepository {
  Future<void> create();
  Future<void> update();
}
```

#### **D - Dependency Inversion Principle**

Dependa de abstrações, não de implementações concretas.

```dart
// ✅ Depende da interface, não da implementação
class GetProductUseCase {
  final IProductRepository repository;

  GetProductUseCase(this.repository);
}
```

---

## 📚 Estrutura de Camadas

### Organização do Projeto

```
setteone_crm/
├── packages/core/          # 🎯 Pacote privado (lógica de negócio)
└── mobile/                 # 📱 Aplicativo Flutter (UI)
```

### Core Package (Lógica de Negócio)

```
core/
└── lib/src/
    ├── services/           # Features organizadas por domínio
    │   ├── auth/
    │   │   ├── domain/     # 🔵 Camada de Domínio
    │   │   │   ├── entities/
    │   │   │   ├── repositories/  (interfaces)
    │   │   │   └── usecases/
    │   │   └── data/       # 🟢 Camada de Dados
    │   │       ├── models/
    │   │       ├── datasources/
    │   │       └── repositories/  (implementações)
    │   │
    │   ├── sale/
    │   ├── product/
    │   └── ...
    │
    ├── config/             # Configurações globais
    ├── theme/              # Tema e estilos
    ├── database/           # Firebase setup
    └── errors/             # Exceções customizadas
```

### Mobile App (Apresentação)

```
mobile/
└── lib/src/
    ├── modules/            # 🎨 Módulos de Features
    │   ├── auth/
    │   │   ├── view/       # UI (Pages, Widgets, Dialogs)
    │   │   │   ├── pages/
    │   │   │   ├── widgets/
    │   │   │   └── dialogs/
    │   │   ├── viewmodel/  # BLoC/Cubit (State Management)
    │   │   │   └── bloc/
    │   │   └── auth_module.dart  # DI + Routes
    │   │
    │   ├── sale/
    │   ├── product/
    │   └── ...
    │
    └── common/             # Código compartilhado
        ├── blocs/          # BLoCs globais (Tenant, Auth)
        ├── widgets/        # Widgets reutilizáveis
        ├── utils/          # Utilitários
        └── services/       # Serviços globais
```

---

## 🔄 Fluxo de Dados (MVVM + Clean Architecture)

### Diagrama do Fluxo

```
┌─────────────────────────────────────────────────────────────┐
│                        MOBILE APP                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐         ┌──────────────┐                │
│  │     VIEW     │ ◄────── │  VIEWMODEL   │                │
│  │   (Pages)    │         │   (BLoC)     │                │
│  └──────────────┘         └──────┬───────┘                │
│                                  │                          │
│                                  │ Events/Methods           │
│                                  ▼                          │
└──────────────────────────────────┼──────────────────────────┘
                                   │
                     ┌─────────────┴─────────────┐
                     │      CORE PACKAGE         │
                     └───────────────────────────┘
                                   │
                     ┌─────────────▼─────────────┐
                     │        USE CASES          │ 🔵 Domain Layer
                     │  (Business Logic)         │
                     └─────────────┬─────────────┘
                                   │
                     ┌─────────────▼─────────────┐
                     │  REPOSITORY (Interface)   │ 🔵 Domain Layer
                     └─────────────┬─────────────┘
                                   │
                     ┌─────────────▼─────────────┐
                     │  REPOSITORY (Impl)        │ 🟢 Data Layer
                     └─────────────┬─────────────┘
                                   │
                     ┌─────────────▼─────────────┐
                     │      DATA SOURCE          │ 🟢 Data Layer
                     │  (Firestore/HTTP)         │
                     └───────────────────────────┘
                                   │
                     ┌─────────────▼─────────────┐
                     │   EXTERNAL SERVICES       │
                     │  (Firebase/Cloud Fns)     │
                     └───────────────────────────┘
```

### Fluxo Detalhado

#### 1. **User Action (View)**

```dart
// sale_order_page.dart
ElevatedButton(
  onPressed: () {
    context.read<SaleOrderBloc>().add(
      LoadSaleOrders(sellerIds: [currentUser.odooId]),
    );
  },
  child: Text('Carregar Pedidos'),
)
```

#### 2. **Event Handling (ViewModel/BLoC)**

```dart
// sale_order_bloc.dart
on<LoadSaleOrders>((event, emit) async {
  emit(SaleOrderLoading());

  final result = await getSaleOrderUseCase(
    GetSaleOrderParams(sellerIds: event.sellerIds),
  );

  result.fold(
    (failure) => emit(SaleOrderError(failure.message)),
    (orders) => emit(SaleOrderLoaded(orders)),
  );
});
```

#### 3. **Use Case (Domain Layer)**

```dart
// get_sale_order_usecase.dart
class GetSaleOrderUseCase {
  final ISaleOrderRepository repository;

  GetSaleOrderUseCase(this.repository);

  Future<SaleOrderPaginationResult> call(
    GetSaleOrderParams params,
  ) async {
    return await repository.getSaleOrders(
      sellerIds: params.sellerIds,
      lastDocument: params.lastDocument,
    );
  }
}
```

#### 4. **Repository Interface (Domain Layer)**

```dart
// i_sale_order_repository.dart
abstract interface class ISaleOrderRepository {
  Future<SaleOrderPaginationResult> getSaleOrders({
    List<int>? sellerIds,
    DocumentSnapshot? lastDocument,
  });
}
```

#### 5. **Repository Implementation (Data Layer)**

```dart
// sale_order_repository_impl.dart
class SaleOrderRepositoryImpl implements ISaleOrderRepository {
  final ISaleOrderDataSource dataSource;

  SaleOrderRepositoryImpl(this.dataSource);

  @override
  Future<SaleOrderPaginationResult> getSaleOrders({
    List<int>? sellerIds,
    DocumentSnapshot? lastDocument,
  }) async {
    return await dataSource.getSaleOrders(
      sellerIds: sellerIds,
      lastDocument: lastDocument,
    );
  }
}
```

#### 6. **Data Source (Data Layer)**

```dart
// firestore_sale_order_datasource.dart
class FirestoreSaleOrderDataSource implements ISaleOrderDataSource {
  final FirestoreService firestoreService;

  @override
  Future<SaleOrderPaginationResult> getSaleOrders({
    List<int>? sellerIds,
    DocumentSnapshot? lastDocument,
  }) async {
    Query query = firestoreService.saleOrders
        .where('user_id', whereIn: sellerIds)
        .orderBy('date_order', descending: true);

    final snapshot = await query.get();

    return SaleOrderPaginationResult(
      saleOrders: snapshot.docs
          .map((doc) => SaleOrderModel.fromFirestore(doc))
          .toList(),
      lastDocument: snapshot.docs.last,
      hasMore: snapshot.docs.length == 20,
    );
  }
}
```

---

## 🏢 Multi-Tenancy

### Conceito

Cada **tenant** (empresa/organização) tem seus dados completamente isolados no Firestore.

### Estrutura Firestore

```
firestore/
├── users/                          # Usuários globais
│   └── {userId}/                   # Firebase Auth UID
│       ├── email: "user@email.com"
│       ├── tenantId: "tenant123"   # Referência ao tenant
│       ├── odooId: 42
│       └── role: "seller"
│
├── tenants/                        # Dados por tenant
│   └── {tenantId}/
│       ├── sale_order/
│       │   └── {orderId}/
│       ├── product_product/
│       ├── res_partner/
│       ├── expense/
│       └── ...
│
└── system/                         # Dados do sistema
    ├── tenants/
    └── features/
```

### Fluxo de Tenant Resolution

```dart
1. User faz login (Firebase Auth)
   ↓
2. AuthBloc busca documento do usuário em /users/{userId}
   ↓
3. Obtém tenantId do documento
   ↓
4. TenantCubit armazena tenantId
   ↓
5. FirestoreService é inicializado com tenantId
   ↓
6. Todas as queries são automaticamente isoladas por tenant
```

### FirestoreService (Tenant-Aware)

```dart
class FirestoreService {
  final String tenantId;

  FirestoreService({required this.tenantId});

  CollectionReference get saleOrders =>
    _firestore
      .collection('tenants')
      .doc(tenantId)
      .collection('sale_order');

  CollectionReference get products =>
    _firestore
      .collection('tenants')
      .doc(tenantId)
      .collection('product_product');
}
```

### Tenant Context Service

```dart
class TenantContextService {
  String? _currentTenantId;

  String? get currentTenantId => _currentTenantId;

  Future<void> setTenant(String tenantId) async {
    _currentTenantId = tenantId;
  }

  void clearTenant() {
    _currentTenantId = null;
  }
}
```

---

## 🔄 State Management

### BLoC Pattern (Business Logic Component)

Usamos **flutter_bloc** para gerenciar estado de forma previsível.

#### Estrutura de um BLoC

```dart
// Events (Ações do usuário)
abstract class SaleOrderEvent {}

class LoadSaleOrders extends SaleOrderEvent {
  final List<int> sellerIds;
  LoadSaleOrders({required this.sellerIds});
}

// States (Estados da UI)
abstract class SaleOrderState {}

class SaleOrderInitial extends SaleOrderState {}
class SaleOrderLoading extends SaleOrderState {}
class SaleOrderLoaded extends SaleOrderState {
  final List<SaleOrder> orders;
  SaleOrderLoaded(this.orders);
}
class SaleOrderError extends SaleOrderState {
  final String message;
  SaleOrderError(this.message);
}

// BLoC (Lógica)
class SaleOrderBloc extends Bloc<SaleOrderEvent, SaleOrderState> {
  final GetSaleOrderUseCase getSaleOrderUseCase;

  SaleOrderBloc({required this.getSaleOrderUseCase})
      : super(SaleOrderInitial()) {
    on<LoadSaleOrders>(_onLoadSaleOrders);
  }

  Future<void> _onLoadSaleOrders(
    LoadSaleOrders event,
    Emitter<SaleOrderState> emit,
  ) async {
    emit(SaleOrderLoading());

    try {
      final result = await getSaleOrderUseCase(
        GetSaleOrderParams(sellerIds: event.sellerIds),
      );
      emit(SaleOrderLoaded(result.saleOrders));
    } catch (e) {
      emit(SaleOrderError(e.toString()));
    }
  }
}
```

#### Uso na View

```dart
BlocBuilder<SaleOrderBloc, SaleOrderState>(
  builder: (context, state) {
    if (state is SaleOrderLoading) {
      return CircularProgressIndicator();
    }

    if (state is SaleOrderLoaded) {
      return ListView.builder(
        itemCount: state.orders.length,
        itemBuilder: (context, index) {
          return SaleOrderCard(order: state.orders[index]);
        },
      );
    }

    if (state is SaleOrderError) {
      return Text('Erro: ${state.message}');
    }

    return Container();
  },
)
```

### BLoCs Globais vs Locais

#### **Globais** (Singleton, persistem durante toda a sessão)

- `AuthBloc` - Autenticação do usuário
- `TenantCubit` - Contexto do tenant atual

#### **Locais** (Por feature, recriados a cada navegação)

- `SaleOrderBloc` - Estado dos pedidos
- `ProductBloc` - Estado dos produtos
- `ExpenseBloc` - Estado das despesas

---

## 💉 Dependency Injection

### Flutter Modular

Usamos **flutter_modular** para DI e roteamento.

#### Estrutura de um Módulo

```dart
class SaleModule extends Module {
  @override
  void binds(Injector i) {
    // DataSource
    i.add<ISaleOrderDataSource>(
      () => FirestoreSaleOrderDataSource(
        firestoreService: i.get<FirestoreService>(),
      ),
    );

    // Repository
    i.add<ISaleOrderRepository>(
      () => SaleOrderRepositoryImpl(i.get<ISaleOrderDataSource>()),
    );

    // Use Cases
    i.add(() => GetSaleOrderUseCase(i.get<ISaleOrderRepository>()));
    i.add(() => CreateSaleOrderUseCase(i.get<ISaleOrderRepository>()));

    // BLoC (não singleton, recriado a cada navegação)
    i.add(
      () => SaleOrderBloc(
        getSaleOrderUseCase: i.get<GetSaleOrderUseCase>(),
        createSaleOrderUseCase: i.get<CreateSaleOrderUseCase>(),
      ),
    );
  }

  @override
  void routes(RouteManager r) {
    r.child('/', child: (_) => const SaleOrderPage());
    r.child('/form', child: (_) => const SaleOrderFormPage());
  }
}
```

#### AppModule (Raiz)

```dart
class AppModule extends Module {
  @override
  void binds(Injector i) {
    // Globais
    i.addLazySingleton<FirebaseAuth>(() => FirebaseAuth.instance);
    i.addLazySingleton<TenantContextService>(() => TenantContextService());

    // Auth (global)
    bindAuthDependencies(i);

    // Tenant-specific (recriados ao trocar tenant)
    bindTenantDependencies(i);
  }

  @override
  void routes(RouteManager r) {
    r.module('/', module: HomeModule());
    r.module('/auth', module: AuthModule());
  }
}
```

---

## 🧱 Estrutura de Features

Cada feature segue a mesma estrutura modular:

```
sale/
├── domain/                 # 🔵 Camada de Domínio (core)
│   ├── entities/
│   │   ├── sale_order.dart
│   │   └── sale_order_line_item.dart
│   ├── repositories/
│   │   └── i_sale_order_repository.dart
│   └── usecases/
│       ├── get_sale_order_usecase.dart
│       ├── create_sale_order_usecase.dart
│       └── update_sale_order_usecase.dart
│
├── data/                   # 🟢 Camada de Dados (core)
│   ├── models/
│   │   ├── sale_order_model.dart        # extends SaleOrder
│   │   └── sale_order_line_item_model.dart
│   ├── datasources/
│   │   └── firestore_sale_order_datasource.dart
│   └── repositories/
│       └── sale_order_repository_impl.dart
│
└── (mobile) modules/sale/  # 🎨 Camada de Apresentação (mobile)
    ├── view/
    │   ├── pages/
    │   │   ├── sale_order_page.dart
    │   │   └── sale_order_form_page.dart
    │   ├── widgets/
    │   │   └── sale_order_card.dart
    │   └── dialogs/
    │       └── confirm_order_dialog.dart
    ├── viewmodel/
    │   └── bloc/
    │       ├── sale_order_bloc.dart
    │       ├── sale_order_event.dart
    │       └── sale_order_state.dart
    └── sale_module.dart
```

---

## 📝 Padrões de Código

### Entities vs Models

#### **Entity** (Domain Layer)

```dart
class SaleOrder {
  final String id;
  final String name;
  final int partnerId;
  final DateTime dateOrder;
  final double amountTotal;

  const SaleOrder({
    required this.id,
    required this.name,
    required this.partnerId,
    required this.dateOrder,
    required this.amountTotal,
  });

  @override
  bool operator ==(Object other) =>
    identical(this, other) ||
    other is SaleOrder &&
    runtimeType == other.runtimeType &&
    id == other.id;

  @override
  int get hashCode => id.hashCode;
}
```

#### **Model** (Data Layer)

```dart
class SaleOrderModel extends SaleOrder {
  const SaleOrderModel({
    required super.id,
    required super.name,
    required super.partnerId,
    required super.dateOrder,
    required super.amountTotal,
  });

  factory SaleOrderModel.fromFirestore(DocumentSnapshot doc) {
    final data = doc.data() as Map<String, dynamic>;

    return SaleOrderModel(
      id: doc.id,
      name: data['name'] ?? '',
      partnerId: data['partner_id'] ?? 0,
      dateOrder: (data['date_order'] as Timestamp).toDate(),
      amountTotal: (data['amount_total'] ?? 0.0).toDouble(),
    );
  }

  Map<String, dynamic> toMap() {
    return {
      'name': name,
      'partner_id': partnerId,
      'date_order': Timestamp.fromDate(dateOrder),
      'amount_total': amountTotal,
    };
  }

  factory SaleOrderModel.fromEntity(SaleOrder entity) {
    return SaleOrderModel(
      id: entity.id,
      name: entity.name,
      partnerId: entity.partnerId,
      dateOrder: entity.dateOrder,
      amountTotal: entity.amountTotal,
    );
  }
}
```

### Use Case Pattern

```dart
class GetSaleOrderUseCase {
  final ISaleOrderRepository repository;

  GetSaleOrderUseCase(this.repository);

  Future<SaleOrderPaginationResult> call(GetSaleOrderParams params) async {
    return await repository.getSaleOrders(
      sellerIds: params.sellerIds,
      lastDocument: params.lastDocument,
      searchQuery: params.searchQuery,
    );
  }
}

class GetSaleOrderParams {
  final List<int>? sellerIds;
  final DocumentSnapshot? lastDocument;
  final String? searchQuery;

  const GetSaleOrderParams({
    this.sellerIds,
    this.lastDocument,
    this.searchQuery,
  });
}
```

### Error Handling

```dart
// Custom Exceptions
class ServerException implements Exception {
  final String message;
  ServerException(this.message);
}

// Failures
abstract class Failure {
  final String message;
  const Failure(this.message);
}

class ServerFailure extends Failure {
  const ServerFailure(super.message);
}

// Either Pattern (opcional - se usar dartz ou similar)
Future<Either<Failure, List<Product>>> getProducts() async {
  try {
    final products = await dataSource.getProducts();
    return Right(products);
  } on ServerException catch (e) {
    return Left(ServerFailure(e.message));
  } catch (e) {
    return Left(ServerFailure('Erro desconhecido'));
  }
}
```

---

## 🔐 Firebase Rules

### Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isAuthenticated() {
      return request.auth != null;
    }

    function belongsToTenant(tenantId) {
      return isAuthenticated() &&
             get(/databases/$(database)/documents/users/$(request.auth.uid)).data.tenantId == tenantId;
    }

    // Users collection (read own document)
    match /users/{userId} {
      allow read: if isAuthenticated() && request.auth.uid == userId;
      allow write: if false;
    }

    // Tenant data
    match /tenants/{tenantId}/{document=**} {
      allow read, write: if belongsToTenant(tenantId);
    }

    // System data (admin only)
    match /system/{document=**} {
      allow read: if isAuthenticated();
      allow write: if false;
    }
  }
}
```

---

## 🚀 Performance

### Paginação

```dart
class InfiniteScrollMixin {
  final ScrollController scrollController = ScrollController();
  bool _isLoadingMore = false;

  void setupInfiniteScroll(Function loadMore) {
    scrollController.addListener(() {
      if (scrollController.position.pixels >=
          scrollController.position.maxScrollExtent * 0.8) {
        if (!_isLoadingMore) {
          _isLoadingMore = true;
          loadMore();
        }
      }
    });
  }
}
```

### Caching (Opcional)

```dart
class CachedRepository {
  final Map<String, CacheEntry> _cache = {};
  final Duration cacheDuration = Duration(minutes: 5);

  Future<List<Product>> getProducts() async {
    final cacheKey = 'products';

    if (_cache.containsKey(cacheKey)) {
      final entry = _cache[cacheKey]!;
      if (DateTime.now().difference(entry.timestamp) < cacheDuration) {
        return entry.data as List<Product>;
      }
    }

    final products = await dataSource.getProducts();
    _cache[cacheKey] = CacheEntry(
      data: products,
      timestamp: DateTime.now(),
    );

    return products;
  }
}
```

---

## 📊 Diagramas

### Class Diagram (Sale Order Feature)

```
┌─────────────────────────────────────┐
│       SaleOrderPage (View)          │
│  - displays UI                      │
│  - listens to BLoC states           │
└──────────────┬──────────────────────┘
               │ uses
               ▼
┌─────────────────────────────────────┐
│    SaleOrderBloc (ViewModel)        │
│  - handles events                   │
│  - emits states                     │
│  - calls use cases                  │
└──────────────┬──────────────────────┘
               │ depends on
               ▼
┌─────────────────────────────────────┐
│   GetSaleOrderUseCase (Domain)      │
│  - business logic                   │
│  - orchestrates repository          │
└──────────────┬──────────────────────┘
               │ depends on
               ▼
┌─────────────────────────────────────┐
│ ISaleOrderRepository (Interface)    │
│  - defines contract                 │
└──────────────┬──────────────────────┘
               │ implemented by
               ▼
┌─────────────────────────────────────┐
│ SaleOrderRepositoryImpl (Data)      │
│  - implements repository            │
│  - delegates to data source         │
└──────────────┬──────────────────────┘
               │ depends on
               ▼
┌─────────────────────────────────────┐
│ FirestoreSaleOrderDataSource (Data) │
│  - accesses Firebase                │
│  - transforms data to models        │
└─────────────────────────────────────┘
```

---

## 🧪 Testes

### Unit Tests (Use Cases)

```dart
test('should return list of sale orders from repository', () async {
  // Arrange
  final mockRepository = MockSaleOrderRepository();
  final useCase = GetSaleOrderUseCase(mockRepository);
  final params = GetSaleOrderParams(sellerIds: [1, 2]);

  when(mockRepository.getSaleOrders(sellerIds: [1, 2]))
      .thenAnswer((_) async => mockSaleOrderList);

  // Act
  final result = await useCase(params);

  // Assert
  expect(result.saleOrders, equals(mockSaleOrderList.saleOrders));
  verify(mockRepository.getSaleOrders(sellerIds: [1, 2]));
});
```

### Widget Tests (UI)

```dart
testWidgets('should display sale orders when loaded', (tester) async {
  // Arrange
  final mockBloc = MockSaleOrderBloc();
  when(mockBloc.state).thenReturn(
    SaleOrderLoaded([mockSaleOrder]),
  );

  // Act
  await tester.pumpWidget(
    BlocProvider.value(
      value: mockBloc,
      child: MaterialApp(home: SaleOrderPage()),
    ),
  );

  // Assert
  expect(find.text(mockSaleOrder.name), findsOneWidget);
});
```

---

## 📚 Referências

- [Clean Architecture - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Flutter BLoC Package](https://bloclibrary.dev)
- [Flutter Modular](https://modular.flutterando.com.br)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Firebase Multi-tenancy](https://firebase.google.com/docs/firestore/solutions/multi-tenancy)

---

**Última atualização**: Novembro 2025
