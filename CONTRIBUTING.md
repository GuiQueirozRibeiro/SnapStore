# 🤝 Guia de Contribuição - Setteone CRM

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Convenções de Código](#convenções-de-código)
- [Estrutura de Arquivos](#estrutura-de-arquivos)
- [Padrões de Desenvolvimento](#padrões-de-desenvolvimento)
- [Commits e Branches](#commits-e-branches)
- [Pull Requests](#pull-requests)
- [Testes](#testes)

---

## 🎯 Visão Geral

Este documento define os padrões e convenções para contribuir com o **Setteone CRM**. Seguir estas diretrizes garante:

- ✅ Código consistente e legível
- ✅ Facilidade de manutenção
- ✅ Menor chance de bugs
- ✅ Melhor colaboração em equipe

---

## 💻 Convenções de Código

### Nomenclatura

#### **Arquivos e Pastas**

- Use `snake_case` para nomes de arquivos e pastas

```
✅ CORRETO
sale_order_page.dart
product_repository_impl.dart
firestore_expense_datasource.dart

❌ ERRADO
SaleOrderPage.dart
productRepositoryImpl.dart
FirestoreExpenseDatasource.dart
```

#### **Classes**

- Use `PascalCase` para nomes de classes

```dart
✅ CORRETO
class SaleOrderBloc { }
class ProductRepository { }
class UserEntity { }

❌ ERRADO
class saleOrderBloc { }
class product_repository { }
class user_entity { }
```

#### **Variáveis e Métodos**

- Use `camelCase` para variáveis, métodos e parâmetros

```dart
✅ CORRETO
String userName;
int productId;
void loadSaleOrders() { }
Future<User> getCurrentUser() { }

❌ ERRADO
String UserName;
int product_id;
void LoadSaleOrders() { }
Future<User> get_current_user() { }
```

#### **Constantes**

- Use `camelCase` ou `UPPER_SNAKE_CASE` para constantes

```dart
✅ CORRETO
const String apiKey = 'xxx';
const int pageSize = 20;
static const int MAX_RETRY_ATTEMPTS = 3;

❌ ERRADO
const String API_KEY = 'xxx';
const int PageSize = 20;
```

#### **Interfaces**

- Prefixe interfaces com `I`

```dart
✅ CORRETO
abstract interface class IRepository { }
abstract interface class ISaleOrderDataSource { }

❌ ERRADO
abstract interface class Repository { }
abstract interface class SaleOrderDataSource { }
```

#### **Implementações**

- Sufixe implementações com `Impl`

```dart
✅ CORRETO
class SaleOrderRepositoryImpl implements ISaleOrderRepository { }
class ProductDataSourceImpl implements IProductDataSource { }

❌ ERRADO
class SaleOrderRepository implements ISaleOrderRepository { }
class FirestoreProductDataSource implements IProductDataSource { }
```

---

### Documentação de Código

#### **Documentação de Classes**

Use comentários `///` para documentar classes, métodos e parâmetros públicos:

```dart
/// Representa um pedido de venda no sistema.
///
/// Esta entidade contém todas as informações relacionadas a um pedido,
/// incluindo dados do cliente, itens do pedido e valores totais.
class SaleOrder {
  /// Identificador único do pedido no Firestore
  final String id;

  /// Nome/número do pedido (ex: "SO-12345")
  final String name;

  /// ID do cliente no Odoo
  final int partnerId;

  /// Data de criação do pedido
  final DateTime dateOrder;

  /// Valor total do pedido incluindo impostos
  final double amountTotal;

  const SaleOrder({
    required this.id,
    required this.name,
    required this.partnerId,
    required this.dateOrder,
    required this.amountTotal,
  });
}
```

#### **Documentação de Métodos**

```dart
/// Busca pedidos de venda com filtros opcionais.
///
/// Retorna uma lista paginada de pedidos filtrados por vendedor.
///
/// Parâmetros:
/// - [sellerIds]: Lista de IDs dos vendedores para filtrar
/// - [lastDocument]: Documento inicial para paginação
/// - [searchQuery]: Texto para busca por nome ou cliente
///
/// Retorna um [SaleOrderPaginationResult] contendo:
/// - Lista de pedidos
/// - Documento da última posição (para paginação)
/// - Flag indicando se há mais resultados
///
/// Throws:
/// - [ServerException] se houver erro na comunicação com Firestore
Future<SaleOrderPaginationResult> getSaleOrders({
  List<int>? sellerIds,
  DocumentSnapshot? lastDocument,
  String? searchQuery,
}) async {
  // implementação...
}
```

#### **Comentários Inline**

Use comentários inline apenas quando necessário para explicar **por que** algo foi feito, não **o que** está sendo feito:

```dart
✅ CORRETO
// Força recarga após 3 tentativas falhas devido a bug no Firestore listener
if (retryCount >= 3) {
  await forceReload();
}

// Divide em chunks de 10 devido à limitação do Firestore whereIn
final chunks = sellerIds.chunked(10);

❌ ERRADO (óbvio demais)
// Incrementa o contador
counter++;

// Checa se a lista está vazia
if (list.isEmpty) { }
```

#### **TODOs e FIXMEs**

```dart
// TODO(guilherme): Implementar cache local para melhorar performance
// FIXME: Race condition ao fazer logout durante carregamento
// HACK: Workaround temporário até Firebase corrigir o bug #12345
```

---

### Formatação

#### **Imports**

Organize imports em três grupos com linha em branco entre eles:

```dart
// 1. Dart SDK
import 'dart:async';
import 'dart:convert';

// 2. Packages externos
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:cloud_firestore/cloud_firestore.dart';

// 3. Imports internos (core e local)
import 'package:core/core.dart';
import 'package:sette_one_crm/src/common/utils/dialog_mixin_util.dart';
```

#### **Linha em Branco**

```dart
class MyClass {
  final String field1;
  final int field2;

  MyClass({required this.field1, required this.field2});

  void method1() {
    // implementação
  }

  void method2() {
    // implementação
  }
}
```

#### **Tamanho de Linha**

- Limite sugerido: 80-100 caracteres
- Use quebra de linha para melhorar legibilidade

```dart
✅ CORRETO
return SaleOrderModel(
  id: doc.id,
  name: data['name'] ?? '',
  partnerId: data['partner_id'] ?? 0,
  dateOrder: (data['date_order'] as Timestamp).toDate(),
  amountTotal: (data['amount_total'] ?? 0.0).toDouble(),
);

❌ EVITAR (muito longo)
return SaleOrderModel(id: doc.id, name: data['name'] ?? '', partnerId: data['partner_id'] ?? 0, dateOrder: (data['date_order'] as Timestamp).toDate());
```

---

### Boas Práticas

#### **Imutabilidade**

Prefira objetos imutáveis sempre que possível:

```dart
✅ CORRETO
class Product {
  final String id;
  final String name;
  final double price;

  const Product({
    required this.id,
    required this.name,
    required this.price,
  });

  Product copyWith({String? name, double? price}) {
    return Product(
      id: id,
      name: name ?? this.name,
      price: price ?? this.price,
    );
  }
}

❌ EVITAR
class Product {
  String id;
  String name;
  double price;

  Product(this.id, this.name, this.price);
}
```

#### **Null Safety**

Use null safety adequadamente:

```dart
✅ CORRETO
String? getUserName(User? user) {
  return user?.name;
}

final name = user?.name ?? 'Anônimo';

❌ EVITAR
String getUserName(User user) {
  return user.name!;  // Perigoso!
}
```

#### **Async/Await**

```dart
✅ CORRETO
Future<List<Product>> loadProducts() async {
  try {
    final result = await repository.getProducts();
    return result;
  } catch (e) {
    throw Exception('Erro ao carregar produtos: $e');
  }
}

❌ EVITAR
Future<List<Product>> loadProducts() {
  return repository.getProducts().then((result) {
    return result;
  }).catchError((e) {
    throw Exception('Erro: $e');
  });
}
```

#### **Equality e HashCode**

Sempre implemente `==` e `hashCode` juntos:

```dart
class Product {
  final String id;
  final String name;

  const Product({required this.id, required this.name});

  @override
  bool operator ==(Object other) =>
    identical(this, other) ||
    other is Product &&
    runtimeType == other.runtimeType &&
    id == other.id &&
    name == other.name;

  @override
  int get hashCode => id.hashCode ^ name.hashCode;
}
```

---

## 📁 Estrutura de Arquivos

### Core Package (Lógica de Negócio)

```
core/lib/src/services/[feature]/
├── domain/
│   ├── entities/
│   │   └── [feature].dart
│   ├── repositories/
│   │   └── i_[feature]_repository.dart
│   └── usecases/
│       ├── get_[feature]_usecase.dart
│       ├── create_[feature]_usecase.dart
│       ├── update_[feature]_usecase.dart
│       └── delete_[feature]_usecase.dart
│
├── data/
│   ├── models/
│   │   └── [feature]_model.dart
│   ├── datasources/
│   │   └── firestore_[feature]_datasource.dart
│   └── repositories/
│       └── [feature]_repository_impl.dart
│
└── [feature].dart  (arquivo barrel - exports públicos)
```

### Mobile App (Apresentação)

```
mobile/lib/src/modules/[feature]/
├── view/
│   ├── pages/
│   │   ├── [feature]_page.dart
│   │   └── [feature]_form_page.dart
│   ├── widgets/
│   │   └── [feature]_card.dart
│   └── dialogs/
│       └── [feature]_dialog.dart
│
├── viewmodel/
│   └── bloc/
│       ├── [feature]_bloc.dart
│       ├── [feature]_event.dart
│       └── [feature]_state.dart
│
└── [feature]_module.dart
```

---

## 🔧 Padrões de Desenvolvimento

### Criando uma Nova Feature

#### 1. **Criar Entities (Domain - Core)**

```dart
// core/lib/src/services/product/domain/entities/product.dart

/// Representa um produto no catálogo.
class Product {
  final String id;
  final String name;
  final double price;
  final bool active;

  const Product({
    required this.id,
    required this.name,
    required this.price,
    required this.active,
  });

  @override
  bool operator ==(Object other) =>
    identical(this, other) ||
    other is Product &&
    runtimeType == other.runtimeType &&
    id == other.id;

  @override
  int get hashCode => id.hashCode;
}
```

#### 2. **Criar Repository Interface (Domain - Core)**

```dart
// core/lib/src/services/product/domain/repositories/i_product_repository.dart

/// Interface para operações de repositório de produtos.
abstract interface class IProductRepository {
  /// Busca todos os produtos ativos.
  Future<List<Product>> getProducts();

  /// Busca um produto pelo ID.
  Future<Product?> getProductById(String id);

  /// Busca produtos por termo de busca.
  Future<List<Product>> searchProducts(String query);
}
```

#### 3. **Criar Use Cases (Domain - Core)**

```dart
// core/lib/src/services/product/domain/usecases/get_products_usecase.dart

/// Caso de uso para buscar lista de produtos.
class GetProductsUseCase {
  final IProductRepository repository;

  GetProductsUseCase(this.repository);

  /// Executa o caso de uso.
  ///
  /// Retorna lista de produtos ativos ordenados por nome.
  Future<List<Product>> call() async {
    return await repository.getProducts();
  }
}
```

#### 4. **Criar Models (Data - Core)**

```dart
// core/lib/src/services/product/data/models/product_model.dart

/// Model de produto com serialização Firestore.
class ProductModel extends Product {
  const ProductModel({
    required super.id,
    required super.name,
    required super.price,
    required super.active,
  });

  /// Cria um ProductModel a partir de um DocumentSnapshot do Firestore.
  factory ProductModel.fromFirestore(DocumentSnapshot doc) {
    final data = doc.data() as Map<String, dynamic>;

    return ProductModel(
      id: doc.id,
      name: data['name'] ?? '',
      price: (data['list_price'] ?? 0.0).toDouble(),
      active: data['active'] ?? false,
    );
  }

  /// Converte o ProductModel para Map para salvar no Firestore.
  Map<String, dynamic> toMap() {
    return {
      'name': name,
      'list_price': price,
      'active': active,
    };
  }

  /// Cria um ProductModel a partir de uma Entity.
  factory ProductModel.fromEntity(Product entity) {
    return ProductModel(
      id: entity.id,
      name: entity.name,
      price: entity.price,
      active: entity.active,
    );
  }
}
```

#### 5. **Criar DataSource (Data - Core)**

```dart
// core/lib/src/services/product/data/datasources/firestore_product_datasource.dart

/// Interface do DataSource de produtos.
abstract interface class IProductDataSource {
  Future<List<Product>> getProducts();
  Future<Product?> getProductById(String id);
  Future<List<Product>> searchProducts(String query);
}

/// Implementação Firestore do DataSource de produtos.
class FirestoreProductDataSource extends BaseRepository
    implements IProductDataSource {
  FirestoreProductDataSource({required super.firestoreService});

  @override
  Future<List<Product>> getProducts() async {
    return await handleFirestoreOperation(() async {
      final snapshot = await firestoreService.products
          .where('active', isEqualTo: true)
          .orderBy('name')
          .get();

      return snapshot.docs
          .map((doc) => ProductModel.fromFirestore(doc))
          .toList();
    });
  }

  @override
  Future<Product?> getProductById(String id) async {
    return await handleFirestoreOperation(() async {
      final doc = await firestoreService.products.doc(id).get();

      if (!doc.exists) return null;

      return ProductModel.fromFirestore(doc);
    });
  }

  @override
  Future<List<Product>> searchProducts(String query) async {
    return await handleFirestoreOperation(() async {
      final upperQuery = query.toUpperCase();

      final snapshot = await firestoreService.products
          .where('name', isGreaterThanOrEqualTo: upperQuery)
          .where('name', isLessThanOrEqualTo: '$upperQuery\uf8ff')
          .limit(20)
          .get();

      return snapshot.docs
          .map((doc) => ProductModel.fromFirestore(doc))
          .toList();
    });
  }
}
```

#### 6. **Criar Repository Implementation (Data - Core)**

```dart
// core/lib/src/services/product/data/repositories/product_repository_impl.dart

/// Implementação do repositório de produtos.
class ProductRepositoryImpl implements IProductRepository {
  final IProductDataSource dataSource;

  ProductRepositoryImpl(this.dataSource);

  @override
  Future<List<Product>> getProducts() async {
    return await dataSource.getProducts();
  }

  @override
  Future<Product?> getProductById(String id) async {
    return await dataSource.getProductById(id);
  }

  @override
  Future<List<Product>> searchProducts(String query) async {
    return await dataSource.searchProducts(query);
  }
}
```

#### 7. **Criar BLoC (Mobile App)**

```dart
// mobile/lib/src/modules/product/viewmodel/bloc/product_event.dart

/// Eventos do BLoC de produtos.
abstract class ProductEvent {}

/// Evento para carregar lista de produtos.
class LoadProducts extends ProductEvent {}

/// Evento para buscar produto por ID.
class LoadProductById extends ProductEvent {
  final String id;
  LoadProductById(this.id);
}

/// Evento para buscar produtos por termo.
class SearchProducts extends ProductEvent {
  final String query;
  SearchProducts(this.query);
}
```

```dart
// mobile/lib/src/modules/product/viewmodel/bloc/product_state.dart

/// Estados do BLoC de produtos.
abstract class ProductState {}

/// Estado inicial.
class ProductInitial extends ProductState {}

/// Estado de carregamento.
class ProductLoading extends ProductState {}

/// Estado de sucesso com lista de produtos.
class ProductLoaded extends ProductState {
  final List<Product> products;
  ProductLoaded(this.products);
}

/// Estado de erro.
class ProductError extends ProductState {
  final String message;
  ProductError(this.message);
}
```

```dart
// mobile/lib/src/modules/product/viewmodel/bloc/product_bloc.dart

/// BLoC para gerenciar estado de produtos.
class ProductBloc extends Bloc<ProductEvent, ProductState> {
  final GetProductsUseCase getProductsUseCase;
  final GetProductByIdUseCase getProductByIdUseCase;
  final SearchProductsUseCase searchProductsUseCase;

  ProductBloc({
    required this.getProductsUseCase,
    required this.getProductByIdUseCase,
    required this.searchProductsUseCase,
  }) : super(ProductInitial()) {
    on<LoadProducts>(_onLoadProducts);
    on<LoadProductById>(_onLoadProductById);
    on<SearchProducts>(_onSearchProducts);
  }

  Future<void> _onLoadProducts(
    LoadProducts event,
    Emitter<ProductState> emit,
  ) async {
    emit(ProductLoading());

    try {
      final products = await getProductsUseCase();
      emit(ProductLoaded(products));
    } catch (e) {
      emit(ProductError(e.toString()));
    }
  }

  Future<void> _onLoadProductById(
    LoadProductById event,
    Emitter<ProductState> emit,
  ) async {
    emit(ProductLoading());

    try {
      final product = await getProductByIdUseCase(event.id);

      if (product == null) {
        emit(ProductError('Produto não encontrado'));
        return;
      }

      emit(ProductLoaded([product]));
    } catch (e) {
      emit(ProductError(e.toString()));
    }
  }

  Future<void> _onSearchProducts(
    SearchProducts event,
    Emitter<ProductState> emit,
  ) async {
    emit(ProductLoading());

    try {
      final products = await searchProductsUseCase(event.query);
      emit(ProductLoaded(products));
    } catch (e) {
      emit(ProductError(e.toString()));
    }
  }
}
```

#### 8. **Criar Module (Mobile App)**

```dart
// mobile/lib/src/modules/product/product_module.dart

/// Módulo de produtos com DI e rotas.
class ProductModule extends Module {
  @override
  void binds(Injector i) {
    // DataSource
    i.add<IProductDataSource>(
      () => FirestoreProductDataSource(
        firestoreService: i.get<FirestoreService>(),
      ),
    );

    // Repository
    i.add<IProductRepository>(
      () => ProductRepositoryImpl(i.get<IProductDataSource>()),
    );

    // Use Cases
    i.add(() => GetProductsUseCase(i.get<IProductRepository>()));
    i.add(() => GetProductByIdUseCase(i.get<IProductRepository>()));
    i.add(() => SearchProductsUseCase(i.get<IProductRepository>()));

    // BLoC
    i.add(
      () => ProductBloc(
        getProductsUseCase: i.get<GetProductsUseCase>(),
        getProductByIdUseCase: i.get<GetProductByIdUseCase>(),
        searchProductsUseCase: i.get<SearchProductsUseCase>(),
      ),
    );
  }

  @override
  void routes(RouteManager r) {
    r.child('/', child: (_) => const ProductListPage());
    r.child('/detail/:id', child: (_) => ProductDetailPage(
      productId: r.args.params['id'],
    ));
  }
}
```

#### 9. **Criar Pages (Mobile App)**

```dart
// mobile/lib/src/modules/product/view/pages/product_list_page.dart

/// Página de listagem de produtos.
class ProductListPage extends StatefulWidget {
  const ProductListPage({super.key});

  @override
  State<ProductListPage> createState() => _ProductListPageState();
}

class _ProductListPageState extends State<ProductListPage> {
  @override
  void initState() {
    super.initState();
    context.read<ProductBloc>().add(LoadProducts());
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Produtos')),
      body: BlocBuilder<ProductBloc, ProductState>(
        builder: (context, state) {
          if (state is ProductLoading) {
            return const Center(child: CircularProgressIndicator());
          }

          if (state is ProductError) {
            return Center(child: Text('Erro: ${state.message}'));
          }

          if (state is ProductLoaded) {
            if (state.products.isEmpty) {
              return const Center(child: Text('Nenhum produto encontrado'));
            }

            return ListView.builder(
              itemCount: state.products.length,
              itemBuilder: (context, index) {
                final product = state.products[index];
                return ProductCard(product: product);
              },
            );
          }

          return const SizedBox.shrink();
        },
      ),
    );
  }
}
```

---

## 🌿 Commits e Branches

### Branches

#### **Nomenclatura**

```
feature/nome-da-feature
bugfix/descricao-do-bug
hotfix/descricao-urgente
refactor/area-refatorada
docs/tipo-documentacao
```

#### **Exemplos**

```
feature/sale-order-pdf-generation
bugfix/auth-null-seller-id
hotfix/critical-firestore-crash
refactor/sale-order-datasource
docs/architecture-readme
```

### Commits

#### **Formato**

```
<tipo>(<escopo>): <descrição curta>

<corpo opcional - detalhes do que foi feito>

<footer opcional - breaking changes, issues fechados>
```

#### **Tipos**

- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `refactor`: Refatoração sem mudança de comportamento
- `docs`: Documentação
- `style`: Formatação, lint
- `test`: Adição ou correção de testes
- `chore`: Tarefas de build, configs

#### **Exemplos**

```bash
feat(sale): adiciona geração de PDF para cotações

Implementa endpoint para gerar PDF de cotações usando Cloud Function.
Adiciona botão na UI e tratamento de erros.

Closes #123
```

```bash
fix(auth): corrige seller_id null em primeiro login

Race condition causava seller_id null. Implementado flag de processamento
no AuthBloc para prevenir múltiplas chamadas simultâneas.

Fixes #456
```

```bash
refactor(product): remove código duplicado no datasource

Centraliza lógica de busca em método privado reutilizável.
```

---

## 🔍 Pull Requests

### Checklist

Antes de abrir um PR, verifique:

- [ ] Código segue as convenções deste guia
- [ ] Testes foram adicionados/atualizados
- [ ] Documentação foi atualizada (se necessário)
- [ ] Build passa sem erros
- [ ] Não há warnings do analyzer
- [ ] Código foi revisado por você mesmo primeiro

### Template

```markdown
## Descrição

Breve descrição das mudanças realizadas.

## Tipo de Mudança

- [ ] Nova funcionalidade
- [ ] Correção de bug
- [ ] Refatoração
- [ ] Documentação
- [ ] Outro (especificar)

## Como Testar

1. Passo 1
2. Passo 2
3. Resultado esperado

## Screenshots (se aplicável)

## Checklist

- [ ] Código segue convenções
- [ ] Testes adicionados
- [ ] Documentação atualizada
- [ ] Build passa
- [ ] Sem warnings

## Issues Relacionadas

Closes #123
Related to #456
```

---

## 🧪 Testes

### Unit Tests (Use Cases e Repositories)

```dart
// test/core/services/product/domain/usecases/get_products_usecase_test.dart

void main() {
  late MockProductRepository mockRepository;
  late GetProductsUseCase useCase;

  setUp(() {
    mockRepository = MockProductRepository();
    useCase = GetProductsUseCase(mockRepository);
  });

  group('GetProductsUseCase', () {
    test('should return list of products from repository', () async {
      // Arrange
      final mockProducts = [
        Product(id: '1', name: 'Product 1', price: 10.0, active: true),
        Product(id: '2', name: 'Product 2', price: 20.0, active: true),
      ];

      when(mockRepository.getProducts())
          .thenAnswer((_) async => mockProducts);

      // Act
      final result = await useCase();

      // Assert
      expect(result, equals(mockProducts));
      verify(mockRepository.getProducts());
      verifyNoMoreInteractions(mockRepository);
    });

    test('should throw exception when repository fails', () async {
      // Arrange
      when(mockRepository.getProducts())
          .thenThrow(Exception('Failed to load'));

      // Act & Assert
      expect(() => useCase(), throwsException);
    });
  });
}
```

### Widget Tests (UI)

```dart
// test/mobile/modules/product/view/pages/product_list_page_test.dart

void main() {
  late MockProductBloc mockBloc;

  setUp(() {
    mockBloc = MockProductBloc();
  });

  testWidgets('should display loading indicator when loading', (tester) async {
    // Arrange
    when(() => mockBloc.state).thenReturn(ProductLoading());

    // Act
    await tester.pumpWidget(
      MaterialApp(
        home: BlocProvider<ProductBloc>.value(
          value: mockBloc,
          child: const ProductListPage(),
        ),
      ),
    );

    // Assert
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
  });

  testWidgets('should display products when loaded', (tester) async {
    // Arrange
    final mockProducts = [
      Product(id: '1', name: 'Product 1', price: 10.0, active: true),
    ];

    when(() => mockBloc.state).thenReturn(ProductLoaded(mockProducts));

    // Act
    await tester.pumpWidget(
      MaterialApp(
        home: BlocProvider<ProductBloc>.value(
          value: mockBloc,
          child: const ProductListPage(),
        ),
      ),
    );

    // Assert
    expect(find.text('Product 1'), findsOneWidget);
  });
}
```

---

## 📚 Recursos Adicionais

- [Effective Dart](https://dart.dev/guides/language/effective-dart)
- [Flutter Style Guide](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo)
- [Clean Code - Uncle Bob](https://www.amazon.com.br/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

---

**Última atualização**: Novembro 2025
