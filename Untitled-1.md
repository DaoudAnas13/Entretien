## Pack P0 - Lot 1/4 (10 questions)

### P0-Q01 - Java 8 vs 11 vs 17 vs 21: que dois-tu vraiment maîtriser en entretien senior ?

**Question piège**
"Tu dis maîtriser Java 21. Donne-moi les changements qui impactent vraiment une codebase Spring Boot en production, pas juste la liste des features."

### Question simple (ou définition)

**Question**
"Différence entre Java 8, 11, 17 et 21 en production ?"

**Réponse courte**
"Java 11 apporte HTTP Client natif et améliorations JVM. Java 17 stabilise records/sealed classes. Java 21 apporte Virtual Threads pour I/O-bound, avec meilleure lisibilité et throughput."

**Réponse senior**
"Java 8 reste la base legacy (Streams/Lambdas). Java 11 améliore runtime (GC, CDS, HTTP client). Java 17 (LTS) clarifie contrats métier via records/sealed classes. Java 21 (LTS) est critique pour I/O via Virtual Threads tout en maintenant lisibilité impérative. Le vrai enjeu senior est choisir l'abstraction selon profil de charge (CPU vs I/O), pas simplement activer une feature."

---

**Réponse courte**
Java 11 apporte le HTTP Client et des améliorations JVM, Java 17 stabilise records/sealed classes et l’alignement long-term support, Java 21 apporte Virtual Threads et Structured Concurrency (preview). En production, l’impact principal est la simplification du code concurrent, la lisibilité des modèles métier, et des décisions d’architecture plus explicites.

**Réponse senior**
- Java 8 reste la base de beaucoup de legacy (Streams/Lambdas), mais ses patterns de concurrence reposent souvent sur des pools fixes sous-dimensionnés ou surdimensionnés.
- Java 11 améliore l’écosystème runtime (GC, CDS, HTTP client standard), utile pour les microservices.
- Java 17 (LTS) introduit records et sealed classes qui réduisent le boilerplate et clarifient les contrats métier.
- Java 21 (LTS) est critique pour les workloads I/O-bound via Virtual Threads: meilleure lisibilité impérative qu’un code callback-heavy.
- Le vrai enjeu senior: choisir la bonne abstraction selon le profil de charge (CPU-bound vs I/O-bound), pas "activer une feature" par mode.

**Exemple réel (e-commerce)**
Sur un service de checkout qui appelle paiement, fraude et inventaire, le passage vers Java 21 permet de conserver un style bloquant lisible tout en traitant un grand volume de requêtes I/O concurrentes.

**Exemple code (implémentation)**
```java
public record CheckoutResult(String orderId, boolean accepted, String reason) {}

public sealed interface PaymentDecision permits Approved, Rejected {}
public record Approved(String txId) implements PaymentDecision {}
public record Rejected(String message) implements PaymentDecision {}

public class DecisionMapper {
	public String map(PaymentDecision decision) {
		return switch (decision) {
			case Approved a -> "APPROVED:" + a.txId();
			case Rejected r -> "REJECTED:" + r.message();
		};
	}
}
```

**Erreurs fréquentes**
- Citer uniquement les features sans impact architecture.
- Dire que Virtual Threads remplacent tous les modèles réactifs.

**Relance recruteur probable**
"Comment décides-tu entre Virtual Threads et WebFlux ?"

### P0-Q02 - Virtual Threads: quand c’est un gain, quand c’est une erreur ?

**Question piège**
"Si Java 21 a Virtual Threads, pourquoi utiliser encore Reactor/WebFlux ?"

### Question simple (ou définition)

**Question**
"Quand utiliser Virtual Threads vs WebFlux ?"

**Réponse courte**
"Virtual Threads excellents pour I/O bloquante en style impératif. WebFlux reste pertinent pour pipelines réactifs complexes, backpressure native et traitements stream continus."

**Réponse senior**
"Virtual Threads réduisent le coût de blocage par requête mais ne changent pas la nature des limites dépendances (DB/HTTP). WebFlux apporte modèle événementiel, contrôle fin backpressure et opérateurs riches. Pour service CRUD + appels REST, Virtual Threads donnent meilleur ratio lisibilité/maintenance. Pour flux continus (events, ingestion, transformation), Reactor est plus adapté. Choix mesuré sur latence p95/p99, throughput, coût mémoire et complexité cognitive équipe."

---

**Réponse courte**
Virtual Threads excellent pour I/O bloquante en style impératif. WebFlux reste pertinent pour des pipelines réactifs complexes, la backpressure native et des traitements stream continus.

**Réponse senior**
- Virtual Threads réduisent le coût de blocage par requête, mais ne changent pas la nature de tes dépendances (si DB/HTTP saturent, tu restes limité).
- WebFlux apporte un modèle de composition d’événements, un contrôle fin de backpressure, et des opérateurs de transformation riches.
- Pour un service CRUD + appels REST externes, Virtual Threads donnent souvent un meilleur ratio lisibilité/maintenance.
- Pour des flux continus (events, ingestion, transformation en chaîne), Reactor reste plus adapté.
- Le choix doit être mesuré: latence p95/p99, throughput, coût mémoire, complexité cognitive équipe.

**Exemple réel (e-commerce)**
Service "order orchestration": Virtual Threads. Service "reco temps réel depuis flux d’événements": WebFlux + Kafka streams.

**Exemple code (implémentation)**
```java
public class PriceAggregator {
	public List<String> fetchPrices(List<String> skuIds) throws Exception {
		try (var executor = java.util.concurrent.Executors.newVirtualThreadPerTaskExecutor()) {
			var tasks = skuIds.stream()
				.map(sku -> executor.submit(() -> fetchRemotePrice(sku)))
				.toList();

			List<String> prices = new ArrayList<>();
			for (var task : tasks) {
				prices.add(task.get());
			}
			return prices;
		}
	}

	private String fetchRemotePrice(String sku) {
		return "SKU=" + sku + ":99.90";
	}
}
```

**Erreurs fréquentes**
- Ignorer le dimensionnement des pools DB/HTTP même avec Virtual Threads.
- Confondre concurrence et parallélisme CPU.

**Relance recruteur probable**
"Quelles métriques regardes-tu pour valider ce choix ?"

### P0-Q03 - JMM: volatile, synchronized, Atomic* en pratique

**Question piège**
"Explique pourquoi volatile ne suffit pas pour un compteur partagé."

### Question simple (ou définition)

**Question**
"JMM : volatile, synchronized, Atomic en pratique ?"

**Réponse courte**
"volatile garantit la visibilité, pas l'atomicité des opérations composées. Pour compteur, il faut AtomicInteger ou synchronized."

**Réponse senior**
"Java Memory Model définit happens-before, visibilité et ordering. volatile force lecture/écriture en mémoire principale et interdit réordonnances. count++ est non atomique (load, increment, store). AtomicInteger utilise CAS, adapté aux compteurs sous contention modérée. synchronized protège invariants multi-champs et garantit exclusion mutuelle + visibilité. Tester sur profil réaliste avec contentions mesurées."

---

**Réponse courte**
`volatile` garantit la visibilité, pas l’atomicité des opérations composées (read-modify-write). Pour un compteur, il faut `AtomicInteger` ou une section `synchronized`.

**Réponse senior**
- Le Java Memory Model définit happens-before, visibilité et ordering.
- `volatile` force lecture/écriture en mémoire principale et interdit certaines réordonnances.
- `count++` est non atomique (load, increment, store). Plusieurs threads perdent des updates.
- `AtomicInteger` utilise CAS, adapté à des compteurs simples avec forte contention modérée.
- `synchronized` protège des invariants multi-champs et garantit exclusion mutuelle + visibilité.

**Exemple réel (e-commerce)**
Compteur de tentatives de paiement par session: `AtomicInteger` OK. Mise à jour conjointe `status + timestamp + reason`: verrou explicite ou transaction.

**Exemple code (implémentation)**
```java
public class RetryTracker {
	private final java.util.concurrent.atomic.AtomicInteger attempts = new java.util.concurrent.atomic.AtomicInteger(0);
	private volatile long lastAttemptEpochMs;

	public int markAttempt() {
		lastAttemptEpochMs = System.currentTimeMillis();
		return attempts.incrementAndGet();
	}

	public synchronized void resetWithAudit(String reason) {
		attempts.set(0);
		lastAttemptEpochMs = System.currentTimeMillis();
		// persist audit reason in same critical section if in-memory invariant matters
	}
}
```

**Erreurs fréquentes**
- Utiliser `volatile` comme remplacement universel de la synchronisation.
- Oublier que la cohérence métier dépasse parfois un simple champ.

**Relance recruteur probable**
"Quand préfères-tu `LongAdder` à `AtomicLong` ?"

### P0-Q04 - Spring Container: cycle de vie, BeanPostProcessor et proxy

**Question piège**
"À quel moment Spring crée les proxies AOP et pourquoi c’est important ?"

### Question simple (ou définition)

**Question**
"Spring Container : cycle de vie, BeanPostProcessor et proxy ?"

**Réponse courte**
"Les proxies AOP sont créés au moment de l'initialisation des beans via BeanPostProcessor. Cela impacte l'ordre d'initialisation, les dépendances et le comportement runtime."

**Réponse senior**
"Le container instancie bean, injecte dépendances, applique callbacks (Aware, @PostConstruct), puis post-processors. Aspects @Transactional/@Async/@Cacheable reposent sur proxy. Appel interne (self-invocation) contourne le proxy donc l'aspect ne s'applique pas. JDK proxy cible interface; CGLIB sous-classe concrète. Comprendre cette mécanique évite bugs invisibles en prod (transaction absente, cache ignoré, async non déclenché)."

---

**Réponse courte**
Les proxies sont créés au moment de l’initialisation des beans via des post-processors (`BeanPostProcessor`, notamment les auto-proxy creators). Cela impacte l’ordre d’initialisation, les dépendances et le comportement runtime.

**Réponse senior**
- Le container instancie le bean, injecte dépendances, applique callbacks (`Aware`, `@PostConstruct`), puis post-processors.
- Les aspects `@Transactional`, `@Async`, `@Cacheable` reposent souvent sur proxy.
- Si appel interne (`self-invocation`), l’appel contourne le proxy donc l’aspect n’est pas appliqué.
- JDK proxy cible interface; CGLIB sous-classe concrète.
- Comprendre cette mécanique évite des bugs invisibles en prod (transaction absente, cache ignoré, async non déclenché).

**Exemple réel (e-commerce)**
Un service `OrderService` appelle une méthode interne annotée `@Transactional` pour réserver le stock. En prod, aucune transaction n’était ouverte car appel interne direct.

**Exemple code (implémentation)**
```java
@Service
public class OrderService {

	private final StockService stockService;

	public OrderService(StockService stockService) {
		this.stockService = stockService;
	}

	public void placeOrder(String sku, int qty) {
		stockService.reserveInTx(sku, qty); // passe par proxy du bean StockService
	}
}

@Service
class StockService {
	@Transactional
	public void reserveInTx(String sku, int qty) {
		// update stock rows atomically
	}
}
```

**Erreurs fréquentes**
- Mettre `@Transactional` sur une méthode `private`.
- Croire que toutes les annotations Spring fonctionnent sans proxy.

**Relance recruteur probable**
"Comment vérifier à runtime qu’un bean est proxyfié ?"

### P0-Q05 - IoC/DI: pourquoi l’injection constructeur est la norme senior ?

**Question piège**
"Pourquoi éviter l’injection par champ (`@Autowired` sur attribut) dans une équipe senior ?"

### Question simple (ou définition)

**Question**
"IoC/DI : pourquoi l'injection constructeur est la norme senior ?"

**Réponse courte**
"L'injection constructeur rend les dépendances explicites, favorise l'immutabilité, facilite les tests unitaires et évite les états partiellement initialisés."

**Réponse senior**
"Contrat clair : impossible d'instancier sans dépendances requises. Testabilité : instanciation directe sans contexte Spring. Maintenabilité : dépendances visibles révèlent immédiatement le couplage. final sur champs = invariants robustes. Injection par champ cache la complexité et complique la refactorisation. Détecte automatiquement violations SRP (trop de dépendances = service à découper)."

---

**Réponse courte**
L’injection constructeur rend les dépendances explicites, favorise l’immutabilité, facilite les tests unitaires et évite des états partiellement initialisés.

**Réponse senior**
- Contrat clair: impossible d’instancier le service sans dépendances requises.
- Testabilité: instanciation directe sans contexte Spring dans les tests unitaires.
- Maintenabilité: les dépendances visibles dans la signature révèlent immédiatement une classe trop couplée.
- `final` sur les champs = invariants plus robustes.
- L’injection par champ cache la complexité et complique la refactorisation massive.

**Exemple réel (e-commerce)**
Un `CheckoutService` avec 9 dépendances injectées par champ passait en revue. En injection constructeur, l’équipe a identifié une violation SRP et split en 3 services.

**Exemple code (implémentation)**
```java
@Service
public class CheckoutService {

	private final PaymentClient paymentClient;
	private final InventoryClient inventoryClient;
	private final FraudClient fraudClient;

	public CheckoutService(PaymentClient paymentClient,
						   InventoryClient inventoryClient,
						   FraudClient fraudClient) {
		this.paymentClient = paymentClient;
		this.inventoryClient = inventoryClient;
		this.fraudClient = fraudClient;
	}
}
```

**Erreurs fréquentes**
- Mélanger injection constructeur et setter sans raison claire.
- Utiliser `@Lazy` pour masquer des cycles de dépendances au lieu de corriger le design.

**Relance recruteur probable**
"Comment casses-tu une dépendance circulaire proprement ?"

### P0-Q06 - AOP et self-invocation: pourquoi ton @Transactional ne s’applique pas ?

**Question piège**
"J’ai `@Transactional` sur `processPayment()`, mais aucun rollback. Pourquoi ?"

### Question simple (ou définition)

**Question**
"AOP et self-invocation : pourquoi @Transactional ne s'applique pas ?"

**Réponse courte**
"Souvent parce que la méthode est appelée depuis la même classe (self-invocation), donc sans passer par le proxy AOP."

**Réponse senior**
"Advice AOP Spring s'appliquent via proxy externe au bean. Appel interne this.method() bypass le proxy. Solutions propres : extraire la méthode dans un autre bean, ou revoir la frontière transactionnelle. Alternative avancée : AspectJ weaving, mais complexité plus élevée. Toujours définir la transaction au bon niveau d'orchestration métier."

---

**Réponse courte**
Souvent parce que la méthode est appelée depuis la même classe (self-invocation), donc sans passer par le proxy AOP.

**Réponse senior**
- Les advice AOP Spring s’appliquent via proxy externe au bean.
- Appel interne `this.processPayment()` bypass le proxy.
- Solutions propres: extraire la méthode dans un autre bean, ou revoir la frontière transactionnelle.
- Alternative avancée: AspectJ weaving, mais complexité plus élevée.
- Toujours définir la transaction au bon niveau d’orchestration métier.

**Exemple réel (e-commerce)**
Le service de remboursement appelait `this.refundInTx()` depuis une méthode publique; en cas d’échec API PSP, aucune annulation DB n’était faite.

**Exemple code (implémentation)**
```java
@Service
public class RefundFacade {
	private final RefundTxService refundTxService;

	public RefundFacade(RefundTxService refundTxService) {
		this.refundTxService = refundTxService;
	}

	public void refundOrder(String orderId) {
		refundTxService.refundInTx(orderId); // proxy applies @Transactional
	}
}

@Service
class RefundTxService {
	@Transactional
	public void refundInTx(String orderId) {
		// update DB + publish domain event
	}
}
```

**Erreurs fréquentes**
- Annoter des méthodes `private`/`final` et attendre un advice.
- Empiler plusieurs aspects sans comprendre l’ordre d’exécution.

**Relance recruteur probable**
"Comment gères-tu l’ordre entre sécurité, transaction et logging AOP ?"

### P0-Q07 - @Transactional: propagation, isolation, rollback rules

**Question piège**
"Différence concrète entre `REQUIRED` et `REQUIRES_NEW`, et impact métier ?"

### Question simple (ou définition)

**Question**
"@Transactional : propagation, isolation, rollback rules ?"

**Réponse courte**
"REQUIRED rejoint la transaction courante; REQUIRES_NEW suspend l'existante et en ouvre une nouvelle indépendante. Le choix influence la cohérence globale et les effets partiels."

**Réponse senior**
"REQUIRED : cohérence forte d'un use case unique, rollback global si erreur. REQUIRES_NEW : utile pour audit/trace persistants même si flux principal échoue. Isolation (READ_COMMITTED, REPEATABLE_READ, etc.) se choisit selon anomalies à éviter. Rollback par défaut sur RuntimeException; checked exceptions demandent rollbackFor. En microservices, une transaction locale ne couvre pas l'ensemble distribué : compléter avec outbox/saga."

---

**Réponse courte**
`REQUIRED` rejoint la transaction courante; `REQUIRES_NEW` suspend l’existante et en ouvre une nouvelle indépendante. Le choix influence la cohérence globale et les effets partiels.

**Réponse senior**
- `REQUIRED`: cohérence forte d’un use case unique, rollback global si erreur.
- `REQUIRES_NEW`: utile pour audit/trace persistants même si le flux principal échoue.
- Isolation (`READ_COMMITTED`, `REPEATABLE_READ`, etc.) se choisit selon anomalies à éviter (dirty/non-repeatable/phantom reads).
- Rollback par défaut sur RuntimeException; pour checked exceptions, ajouter `rollbackFor`.
- En microservices, une transaction locale ne couvre pas l’ensemble distribué: compléter avec outbox/saga.

**Exemple réel (e-commerce)**
Lors d’un paiement, l’ordre échoue mais l’audit de tentative doit rester persistant: audit en `REQUIRES_NEW`, business en `REQUIRED`.

**Exemple code (implémentation)**
```java
@Service
public class PaymentService {
	private final AuditService auditService;

	public PaymentService(AuditService auditService) {
		this.auditService = auditService;
	}

	@Transactional
	public void pay(String orderId) {
		auditService.logAttempt(orderId); // transaction séparée
		// business tx here
		throw new IllegalStateException("PSP timeout");
	}
}

@Service
class AuditService {
	@Transactional(propagation = Propagation.REQUIRES_NEW)
	public void logAttempt(String orderId) {
		// persist audit row
	}
}
```

**Erreurs fréquentes**
- Mettre `REQUIRES_NEW` partout et casser la cohérence métier.
- Ignorer le coût transactionnel et les locks.

**Relance recruteur probable**
"Comment implémentes-tu un pattern outbox avec ce modèle ?"

### P0-Q08 - OAuth2 + JWT: flow de validation côté resource server

**Question piège**
"Explique le flow complet pour valider un JWT utilisateur dans une API Spring Security."

### Question simple (ou définition)

**Question**
"OAuth2 + JWT : flow de validation côté resource server ?"

**Réponse courte**
"Le client obtient un access token auprès de l'Authorization Server. L'API Resource Server valide signature, issuer, audience, expiration, puis mappe claims en authorities."

**Réponse senior**
"Étape 1 : authn utilisateur côté IdP (OIDC/OAuth2). Étape 2 : émission d'un JWT signé (JWK kid). Étape 3 : API lit le token Bearer et valide cryptographiquement via JWK set. Étape 4 : validations métier (iss, aud, exp, nbf, scopes). Étape 5 : transformation des claims en GrantedAuthority. Sécurité senior : rotation de clés, clock skew maîtrisé, rejet explicite tokens mal formés, distinction access vs ID token."

---

**Réponse courte**
Le client obtient un access token auprès de l’Authorization Server (souvent Authorization Code + PKCE). L’API Resource Server valide signature, issuer, audience, expiration, puis mappe claims en authorities.

**Réponse senior**
- Étape 1: Authn utilisateur côté IdP (OIDC/OAuth2).
- Étape 2: émission d’un JWT signé (JWK kid).
- Étape 3: API lit le token Bearer et valide cryptographiquement via JWK set.
- Étape 4: validations métier supplémentaires: `iss`, `aud`, `exp`, `nbf`, scopes/roles.
- Étape 5: transformation des claims en `GrantedAuthority`.
- Sécurité senior: rotation de clés, clock skew maîtrisé, rejet explicite des tokens mal formés, et distinction access token vs ID token.

**Exemple réel (e-commerce)**
Un token utilisateur avec scope `orders:read` peut lister ses commandes, mais pas accéder au backoffice admin sans role/claim dédié.

**Exemple code (implémentation)**
```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
	return http
		.csrf(csrf -> csrf.disable())
		.authorizeHttpRequests(auth -> auth
			.requestMatchers("/actuator/health").permitAll()
			.requestMatchers("/api/orders/**").hasAuthority("SCOPE_orders:read")
			.anyRequest().authenticated()
		)
		.oauth2ResourceServer(oauth2 -> oauth2
			.jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthConverter()))
		)
		.build();
}

private Converter<Jwt, ? extends AbstractAuthenticationToken> jwtAuthConverter() {
	JwtGrantedAuthoritiesConverter scopes = new JwtGrantedAuthoritiesConverter();
	scopes.setAuthorityPrefix("SCOPE_");
	scopes.setAuthoritiesClaimName("scope");
	return jwt -> new JwtAuthenticationToken(jwt, scopes.convert(jwt));
}
```

**Erreurs fréquentes**
- Utiliser l’ID token comme access token.
- Ne valider que la signature sans vérifier `aud`/`iss`.

**Relance recruteur probable**
"Que fais-tu en cas de rotation de clé et de cache JWK expiré ?"

### P0-Q09 - Filter vs Interceptor: qui fait quoi en sécurité ?

**Question piège**
"Tu mets la validation JWT dans un Interceptor ou un Filter ? Pourquoi ?"

### Question simple (ou définition)

**Question**
"Filter vs Interceptor : qui fait quoi en sécurité ?"

**Réponse courte**
"La validation sécurité bas niveau doit être dans un Filter de la chaîne Spring Security. L'Interceptor intervient plus tard, côté MVC, pour du contrôle applicatif."

**Réponse senior**
"Filters sont au niveau servlet et s'exécutent avant le dispatch MVC. Spring Security repose sur filter chain ordonnée; l'authentification doit être résolue tôt. Interceptors sont adaptés au contexte handler/controller (corrélation, métriques endpoint, règles applicatives légères). Découplage propre : identité dans filter, autorisation métier fine ensuite. Éviter logique sécurité dupliquée dans les contrôleurs."

---

**Réponse courte**
La validation sécurité bas niveau doit être dans un Filter de la chaîne Spring Security (`OncePerRequestFilter`). L’Interceptor intervient plus tard, côté MVC, pour du contrôle applicatif.

**Réponse senior**
- Les Filters sont au niveau servlet et s’exécutent avant le dispatch MVC.
- Spring Security repose sur une filter chain ordonnée; l’authentification doit être résolue tôt.
- Les Interceptors sont adaptés au contexte handler/controller (corrélation, métriques endpoint, règles applicatives légères).
- Découplage propre: identité dans filter, autorisation métier fine ensuite.
- Éviter la logique de sécurité dupliquée dans les contrôleurs.

**Exemple réel (e-commerce)**
Filter: parse/validate token et crée `SecurityContext`. Interceptor: vérifie qu’un vendeur accède uniquement à son propre catalogue selon un header `X-Seller-Id`.

**Exemple code (implémentation)**
```java
@Component
public class CorrelationInterceptor implements HandlerInterceptor {
	@Override
	public boolean preHandle(HttpServletRequest request,
							 HttpServletResponse response,
							 Object handler) {
		String correlationId = request.getHeader("X-Correlation-Id");
		if (correlationId == null || correlationId.isBlank()) {
			response.setStatus(HttpServletResponse.SC_BAD_REQUEST);
			return false;
		}
		return true;
	}
}
```

**Erreurs fréquentes**
- Mélanger authn/authz/app logic dans une seule couche.
- Placer trop de logique blocking dans un interceptor global.

**Relance recruteur probable**
"Comment ordonnes-tu plusieurs filters custom dans Spring Security 6 ?"

### P0-Q10 - Global Exception Handler: @ControllerAdvice + ProblemDetail

**Question piège**
"Comment standardiser les erreurs API sans exposer de détails sensibles ?"

### Question simple (ou définition)

**Question**
"Global Exception Handler : @ControllerAdvice + ProblemDetail ?"

**Réponse courte**
"Avec @RestControllerAdvice, on centralise la traduction des exceptions en ProblemDetail (RFC 7807), en séparant message client, code métier, et détails internes loggés."

**Réponse senior**
"Unifier contrat d'erreur évite réponses incohérentes entre équipes. Mapper explicitement exceptions métier vers statuts HTTP cohérents. Inclure un traceId pour corrélation observabilité. Ne jamais retourner stack trace ou SQL error au client. Ajouter versionnement du code d'erreur pour clients front/mobile. Centraliser réduit la duplication et améliore maintenabilité."

---

**Réponse courte**
Avec `@RestControllerAdvice`, on centralise la traduction des exceptions en `ProblemDetail` (RFC 7807), en séparant message client, code métier, et détails internes loggés.

**Réponse senior**
- Unifier le contrat d’erreur évite les réponses incohérentes entre équipes.
- Mapper explicitement exceptions métier vers statuts HTTP cohérents.
- Inclure un `traceId` pour corrélation observabilité.
- Ne jamais retourner stack trace ou SQL error au client.
- Ajouter versionnement du code d’erreur pour clients front/mobile.

**Exemple réel (e-commerce)**
`OutOfStockException` renvoie 409 avec code `STOCK_CONFLICT`; l’équipe support retrouve immédiatement la trace via `traceId` dans les logs.

**Exemple code (implémentation)**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

	@ExceptionHandler(OutOfStockException.class)
	public ResponseEntity<ProblemDetail> handleOutOfStock(OutOfStockException ex) {
		ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.CONFLICT);
		problem.setTitle("Stock conflict");
		problem.setDetail("Requested quantity is not available");
		problem.setProperty("errorCode", "STOCK_CONFLICT");
		return ResponseEntity.status(HttpStatus.CONFLICT).body(problem);
	}

	@ExceptionHandler(Exception.class)
	public ResponseEntity<ProblemDetail> handleGeneric(Exception ex) {
		ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.INTERNAL_SERVER_ERROR);
		problem.setTitle("Internal error");
		problem.setDetail("Unexpected error");
		return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(problem);
	}
}
```

**Erreurs fréquentes**
- Catch-all trop tôt qui masque les exceptions métier.
- Réponses d’erreur non déterministes selon contrôleur.

**Relance recruteur probable**
"Comment gères-tu la localisation i18n des messages d’erreur côté API ?"

---

## Pack P0 - Lot 2/4 (10 questions)

### P0-Q11 - Spring Boot auto-configuration: comment ça marche et comment override proprement ?

**Question piège**
"Explique précisément comment Spring Boot décide de créer un bean auto-configuré et comment tu l’overrides sans casser l’écosystème."

### Question simple (ou définition)

**Question**
"Spring Boot auto-configuration : comment ça marche et comment override proprement ?"

**Réponse courte**
"Spring Boot applique des classes d'auto-configuration conditionnelles (@ConditionalOnClass, @ConditionalOnProperty, @ConditionalOnMissingBean). Pour override proprement, je fournis un bean explicite côté application ou je pilote par propriété."

**Réponse senior**
"L'auto-config est activée via AutoConfiguration.imports et évaluée dans un ordre déterminé. Chaque bloc est protégé par des conditions pour éviter collisions. Bonne pratique : override ciblé d'un bean précis au lieu d'exclure une auto-config complète. Vérification : endpoint /actuator/conditions et rapport de conditions au démarrage. Piège senior : surcharger un bean sans respecter le contrat attendu par les autres auto-configs provoque des erreurs subtiles (timeouts, pooling, codecs)."

---

**Réponse courte**
Spring Boot applique des classes d’auto-configuration conditionnelles (`@ConditionalOnClass`, `@ConditionalOnProperty`, `@ConditionalOnMissingBean`). Pour override proprement, je fournis un bean explicite côté application ou je pilote par propriété, sans désactiver brutalement tout un module.

**Réponse senior**
- L’auto-config est activée via `AutoConfiguration.imports` et évaluée dans un ordre déterminé.
- Chaque bloc est protégé par des conditions pour éviter des collisions ou des activations inutiles.
- Bonne pratique: override ciblé d’un bean précis, au lieu d’exclure une auto-config complète.
- Vérification: endpoint `/actuator/conditions` et rapport de conditions au démarrage.
- Piège senior: surcharger un bean sans respecter le contrat attendu par les autres auto-configs provoque des erreurs subtiles (timeouts, pooling, codecs).

**Exemple réel (e-commerce)**
L’équipe voulait un `ObjectMapper` custom pour les dates; exclure JacksonAutoConfiguration a cassé la sérialisation d’autres starters. Le bon choix a été de fournir un customizer ciblé.

**Exemple code (implémentation)**
```java
@Configuration
public class JsonConfig {

	@Bean
	Jackson2ObjectMapperBuilderCustomizer jsonCustomizer() {
		return builder -> builder
			.failOnUnknownProperties(false)
			.simpleDateFormat("yyyy-MM-dd'T'HH:mm:ssXXX");
	}
}

@Configuration
@ConditionalOnClass(name = "org.apache.kafka.clients.producer.KafkaProducer")
class CustomKafkaConfig {
	@Bean
	@ConditionalOnMissingBean
	public ProducerFactory<String, String> producerFactory() {
		return new DefaultKafkaProducerFactory<>(Map.of(
			ProducerConfig.ACKS_CONFIG, "all"
		));
	}
}
```

**Erreurs fréquentes**
- Exclure de larges auto-configurations alors qu’un override local suffit.
- Changer un bean framework sans comprendre ses consommateurs.

**Relance recruteur probable**
"Comment analyses-tu une condition non satisfaite en prod ?"

### P0-Q12 - Frontière transactionnelle en architecture hexagonale

**Question piège**
"En hexagonal, tu mets `@Transactional` où exactement ? Dans le domaine, l’application, ou l’adapter ?"

### Question simple (ou définition)

**Question**
"Frontière transactionnelle en architecture hexagonale ?"

**Réponse courte**
"Je place la transaction au niveau service applicatif (cas d'usage), pas dans le domaine pur. Le domaine reste agnostique à l'infrastructure."

**Réponse senior**
"Le domaine porte les règles métier sans dépendance technique Spring/JPA. Le service applicatif orchestre ports entrants/sortants et ouvre la transaction. Les adapters (JPA, messaging) implémentent les ports sans définir la politique transactionnelle globale. Cette séparation permet de tester le domaine sans contexte Spring et d'éviter les effets de bord transactionnels cachés. En distribué, une transaction locale se combine avec outbox/saga pour la cohérence inter-services."

---

**Réponse courte**
Je place la transaction au niveau service applicatif (cas d’usage), pas dans le domaine pur. Le domaine reste agnostique à l’infrastructure.

**Réponse senior**
- Le domaine porte les règles métier, sans dépendance technique Spring/JPA.
- Le service applicatif orchestre ports entrants/sortants et ouvre la transaction.
- Les adapters (JPA, messaging) implémentent les ports, mais ne définissent pas la politique transactionnelle globale.
- Cette séparation permet de tester le domaine sans contexte Spring, et d’éviter les effets de bord transactionnels cachés.
- En distribué, une transaction locale se combine avec outbox/saga pour la cohérence inter-services.

**Exemple réel (e-commerce)**
Use case `PlaceOrder`: validation métier, réserve stock, persistance commande, publication événement `OrderPlaced` via outbox; transaction ouverte dans l’application service.

**Exemple code (implémentation)**
```java
public interface PlaceOrderUseCase {
	OrderId handle(PlaceOrderCommand command);
}

@Service
public class PlaceOrderService implements PlaceOrderUseCase {
	private final OrderRepositoryPort orderRepository;
	private final StockReservationPort stockReservation;
	private final OutboxPort outboxPort;

	public PlaceOrderService(OrderRepositoryPort orderRepository,
							 StockReservationPort stockReservation,
							 OutboxPort outboxPort) {
		this.orderRepository = orderRepository;
		this.stockReservation = stockReservation;
		this.outboxPort = outboxPort;
	}

	@Transactional
	public OrderId handle(PlaceOrderCommand command) {
		stockReservation.reserve(command.items());
		Order order = Order.create(command.customerId(), command.items());
		orderRepository.save(order);
		outboxPort.save("OrderPlaced", order.id().value());
		return order.id();
	}
}
```

**Erreurs fréquentes**
- Annoter les entités domaine avec des annotations techniques non nécessaires.
- Ouvrir/fermer des transactions dans chaque adapter séparément.

**Relance recruteur probable**
"Comment évites-tu le double write DB + Kafka ?"

### P0-Q13 - JWT stateless vs session stateful: quel choix senior ?

**Question piège**
"Le JWT est toujours mieux car stateless, non ?"

### Question simple (ou définition)

**Question**
"JWT stateless vs session stateful : quel choix senior ?"

**Réponse courte**
"JWT stateless réduit la charge de session côté serveur et scale bien, mais complique la révocation immédiate. Session stateful simplifie l'invalidation et certains cas de sécurité."

**Réponse senior**
"JWT : autonomie du token, validation locale rapide, excellent pour API distribuées. Inconvénients : révocation, taille du token, propagation de claims obsolètes. Session : contrôle centralisé, invalidation immédiate, audit simplifié. Choix dépend du contexte : BFF web interne peut préférer session; API publique multi-services préfère access tokens courts + refresh. Stratégie hybride fréquente : JWT court TTL + liste de révocation pour incidents critiques."

---

**Réponse courte**
Non. JWT stateless réduit la charge de session côté serveur et scale bien, mais complique la révocation immédiate. Session stateful simplifie l’invalidation et certains cas de sécurité.

**Réponse senior**
- JWT: autonomie du token, validation locale rapide, excellent pour API distribuées.
- Inconvénients: révocation, taille du token, propagation de claims obsolètes.
- Session: contrôle centralisé, invalidation immédiate, audit simplifié.
- Choix dépend du contexte: BFF web interne peut préférer session; API publique multi-services préfère access tokens courts + refresh.
- Stratégie hybride fréquente: JWT court TTL + liste de révocation pour incidents critiques.

**Exemple réel (e-commerce)**
Marketplace B2C: access token JWT 5 minutes + refresh token rotatif; en cas de compromission, révocation du refresh + blocage temporaire utilisateur.

**Exemple code (implémentation)**
```java
@Bean
SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
	return http
		.securityMatcher("/api/**")
		.sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
		.oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
		.build();
}

@Bean
SecurityFilterChain webSecurity(HttpSecurity http) throws Exception {
	return http
		.securityMatcher("/backoffice/**")
		.sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))
		.formLogin(Customizer.withDefaults())
		.build();
}
```

**Erreurs fréquentes**
- Mettre des données sensibles ou trop volumineuses dans les claims.
- Négliger la rotation de refresh tokens.

**Relance recruteur probable**
"Comment implémenter une révocation quasi immédiate d’access token ?"

### P0-Q14 - `@PreAuthorize` et SpEL avancé: sécurité au niveau méthode

**Question piège**
"Pourquoi sécuriser au niveau méthode si tes endpoints sont déjà protégés ?"

### Question simple (ou définition)

**Question**
"@PreAuthorize et SpEL avancé : sécurité au niveau méthode ?"

**Réponse courte**
"La sécurité endpoint seule est insuffisante en profondeur. Le method-level security protège les use cases même s'ils sont appelés via d'autres chemins (batch, messaging, autre controller)."

**Réponse senior**
"Défense en profondeur : filtre HTTP + règles métier d'accès au niveau service. @PreAuthorize permet règles contextualisées (#orderId, ownership, scopes). SpEL peut déléguer à un bean (@authz.canReadOrder(...)) pour éviter expressions illisibles. Tester explicitement ces règles avec tests sécurité. Attention aux performances si l'expression déclenche des accès DB lourds."

---

**Réponse courte**
La sécurité endpoint seule est insuffisante en profondeur. Le method-level security protège les use cases même s’ils sont appelés via d’autres chemins (batch, messaging, autre controller).

**Réponse senior**
- Défense en profondeur: filtre HTTP + règles métier d’accès au niveau service.
- `@PreAuthorize` permet des règles contextualisées (`#orderId`, ownership, scopes).
- SpEL peut déléguer à un bean (`@authz.canReadOrder(...)`) pour éviter des expressions illisibles.
- Tester explicitement ces règles avec tests sécurité.
- Attention aux performances si l’expression déclenche des accès DB lourds.

**Exemple réel (e-commerce)**
Un support client peut lire les commandes de sa région uniquement. La règle dépend de claims JWT + données en base.

**Exemple code (implémentation)**
```java
@Service
public class OrderQueryService {

	@PreAuthorize("hasAuthority('SCOPE_orders:read') and @authz.canReadOrder(authentication, #orderId)")
	public OrderView getOrder(String orderId) {
		return loadOrder(orderId);
	}

	private OrderView loadOrder(String orderId) {
		return new OrderView(orderId, "PAID");
	}
}

@Component("authz")
class AuthzService {
	public boolean canReadOrder(Authentication authentication, String orderId) {
		return authentication.isAuthenticated() && orderId != null && !orderId.isBlank();
	}
}
```

**Erreurs fréquentes**
- SpEL trop complexe directement dans l’annotation.
- Oublier d’activer `@EnableMethodSecurity`.

**Relance recruteur probable**
"Comment testes-tu cette règle sans lancer tout le contexte ?"

### P0-Q15 - Optimistic vs pessimistic locking: quel lock pour quel conflit ?

**Question piège**
"Dans un stock e-commerce, quand l’optimistic locking est-il insuffisant ?"

### Question simple (ou définition)

**Question**
"Optimistic vs pessimistic locking : quel lock pour quel conflit ?"

**Réponse courte**
"Optimistic locking convient quand les collisions sont rares. Si contention élevée sur les mêmes lignes (produit flash sale), pessimistic locking ou stratégies dédiées peuvent être nécessaires."

**Réponse senior**
"Optimistic (@Version) évite locks longs mais peut générer beaucoup de retries sous forte contention. Pessimistic (FOR UPDATE) réduit les conflits de commit mais augmente le risque de blocage et impacte la latence. Choix guidé par ratio conflits, SLA latence, comportement de retry, coût business d'un échec. Pattern complémentaire : réservation temporaire, partitionnement stock, ou file sérialisée. Un senior mesure d'abord sur production-like load, pas sur intuition."

---

**Réponse courte**
Optimistic locking convient quand les collisions sont rares. Si contention élevée sur les mêmes lignes (produit flash sale), pessimistic locking ou stratégies dédiées peuvent être nécessaires.

**Réponse senior**
- Optimistic (`@Version`) évite locks longs, mais peut générer beaucoup de retries sous forte contention.
- Pessimistic (`FOR UPDATE`) réduit les conflits de commit, mais augmente le risque de blocage et impacte la latence.
- Choix guidé par ratio conflits, SLA latence, comportement de retry, et coût business d’un échec.
- Pattern complémentaire: réservation temporaire, partitionnement stock, ou file sérialisée.
- Un senior mesure d’abord sur production-like load, pas sur intuition.

**Exemple réel (e-commerce)**
Flash sale sneakers: optimistic locking provoquait trop d’échecs. Passage à un modèle de réservation + queue a réduit les oversells.

**Exemple code (implémentation)**
```java
@Entity
public class InventoryItem {
	@Id
	private String sku;

	@Version
	private long version;

	private int available;
}

public interface InventoryRepository extends JpaRepository<InventoryItem, String> {

	@Lock(LockModeType.PESSIMISTIC_WRITE)
	@Query("select i from InventoryItem i where i.sku = :sku")
	Optional<InventoryItem> lockBySku(@Param("sku") String sku);
}
```

**Erreurs fréquentes**
- Ajouter du pessimistic lock partout et dégrader fortement le throughput.
- Ignorer les retries contrôlés côté optimistic.

**Relance recruteur probable**
"Comment évites-tu les deadlocks quand tu locks plusieurs ressources ?"

### P0-Q16 - Caching avec `@Cacheable`: cohérence, invalidation et pièges

**Question piège**
"Pourquoi un cache peut empirer la cohérence métier et comment tu le maîtrises ?"

### Question simple (ou définition)

**Question**
"Caching avec @Cacheable : cohérence, invalidation et pièges ?"

**Réponse courte**
"Le cache accélère la lecture mais peut servir des données obsolètes. Il faut une stratégie explicite d'invalidation, TTL et ownership clair de la source de vérité."

**Réponse senior**
"Toujours définir la donnée source authoritative (DB/service). @Cacheable pour read-heavy, @CacheEvict sur writes pertinents. Attention au cache stampede : utiliser verrouillage local/distribué ou préchargement. Sur données critiques (prix, stock), préférer TTL court + invalidation événementielle. Vérifier la sérialisation, la taille des objets, et le ratio hit/miss en prod."

---

**Réponse courte**
Le cache accélère la lecture mais peut servir des données obsolètes. Il faut une stratégie explicite d’invalidation, TTL et ownership clair de la source de vérité.

**Réponse senior**
- Toujours définir la donnée source authoritative (DB/service).
- `@Cacheable` pour read-heavy, `@CacheEvict` sur writes pertinents.
- Attention au cache stampede: utiliser verrouillage local/distribué ou préchargement.
- Sur données critiques (prix, stock), préférer TTL court + invalidation événementielle.
- Vérifier la sérialisation, la taille des objets, et le ratio hit/miss en prod.

**Exemple réel (e-commerce)**
Le prix produit était caché 30 min: promotions mal appliquées. Correction par TTL 2 min + éviction sur événement `PriceUpdated`.

**Exemple code (implémentation)**
```java
@Service
public class ProductCatalogService {

	@Cacheable(cacheNames = "productBySku", key = "#sku")
	public ProductView getBySku(String sku) {
		return loadFromDb(sku);
	}

	@CacheEvict(cacheNames = "productBySku", key = "#sku")
	public void updatePrice(String sku, BigDecimal newPrice) {
		// update DB
	}

	private ProductView loadFromDb(String sku) {
		return new ProductView(sku, "Sneaker", new BigDecimal("99.90"));
	}
}
```

**Erreurs fréquentes**
- Cacher des méthodes non déterministes.
- Éviction oubliée lors des updates critiques.

**Relance recruteur probable**
"Comment gères-tu un cache distribué multi-instance ?"

### P0-Q17 - Validation avancée: `@Valid`, groups, custom validator

**Question piège**
"Tu valides tout en controller, c’est suffisant ?"

### Question simple (ou définition)

**Question**
"Validation avancée : @Valid, groups, custom validator ?"

**Réponse courte**
"Je combine validation d'entrée (DTO) et validation métier dans le domaine/application. Les groups permettent des règles différentes selon le contexte (création, mise à jour)."

**Réponse senior**
"Bean Validation couvre format/présence/cohérence simple. Les invariants métier complexes restent dans la logique métier, pas seulement annotations. Validation groups évitent de dupliquer des DTO quand les exigences diffèrent. Custom validators pour règles transverses (date de livraison, contraintes pays). Les erreurs sont normalisées via @ControllerAdvice pour un contrat API stable."

---

**Réponse courte**
Non. Je combine validation d’entrée (DTO) et validation métier dans le domaine/application. Les groups permettent des règles différentes selon le contexte (création, mise à jour).

**Réponse senior**
- Bean Validation couvre format/présence/cohérence simple.
- Les invariants métier complexes restent dans la logique métier, pas seulement annotations.
- Validation groups évitent de dupliquer des DTO quand les exigences diffèrent.
- Custom validators pour règles transverses (date de livraison, contraintes pays).
- Les erreurs sont normalisées via `@ControllerAdvice` pour un contrat API stable.

**Exemple réel (e-commerce)**
Création commande exige adresse complète; mise à jour commande ne permet que certains champs. Les groups ont évité des endpoints fragiles.

**Exemple code (implémentation)**
```java
public interface OnCreate {}
public interface OnUpdate {}

public record OrderRequest(
	@NotBlank(groups = {OnCreate.class}) String customerId,
	@NotEmpty(groups = {OnCreate.class}) List<String> itemSkus,
	@Size(max = 200, groups = {OnCreate.class, OnUpdate.class}) String note
) {}

@RestController
@RequestMapping("/api/orders")
public class OrderController {

	@PostMapping
	public ResponseEntity<Void> create(@Validated(OnCreate.class) @RequestBody OrderRequest request) {
		return ResponseEntity.accepted().build();
	}

	@PatchMapping("/{id}")
	public ResponseEntity<Void> update(@PathVariable String id,
									   @Validated(OnUpdate.class) @RequestBody OrderRequest request) {
		return ResponseEntity.noContent().build();
	}
}
```

**Erreurs fréquentes**
- Mettre des règles métiers lourdes dans les annotations de DTO.
- Retourner des erreurs de validation non homogènes.

**Relance recruteur probable**
"Comment gères-tu des messages d’erreur multilingues sans casser le front ?"

### P0-Q18 - Observabilité: logs structurés, métriques et traces corrélées

**Question piège**
"Si un incident prod survient, quelles données regardes-tu en premier ?"

### Question simple (ou définition)

**Question**
"Observabilité : logs structurés, métriques et traces corrélées ?"

**Réponse courte**
"Je pars du traceId pour corréler logs et traces, puis je regarde les métriques SLI/SLO (latence, taux erreur, saturation). L'objectif est d'isoler rapidement le composant dégradé."

**Réponse senior**
"Logs structurés JSON avec champs clés (traceId, orderId, customerIdHash, service). Traces distribuées pour visualiser où la latence s'accumule. Métriques business + techniques : checkout success rate, p95, erreurs PSP, queue lag. Alerting orienté symptômes client, pas seulement CPU/mémoire. Runbook : triage, rollback/feature flag, mitigation, postmortem actionnable."

---

**Réponse courte**
Je pars du `traceId` pour corréler logs et traces, puis je regarde les métriques SLI/SLO (latence, taux erreur, saturation). L’objectif est d’isoler rapidement le composant dégradé.

**Réponse senior**
- Logs structurés JSON avec champs clés (`traceId`, `orderId`, `customerIdHash`, `service`).
- Traces distribuées pour visualiser où la latence s’accumule.
- Métriques business + techniques: checkout success rate, p95, erreurs PSP, queue lag.
- Alerting orienté symptômes client, pas seulement CPU/mémoire.
- Runbook: triage, rollback/feature flag, mitigation, postmortem actionnable.

**Exemple réel (e-commerce)**
Hausse p99 checkout. Les traces ont montré un ralentissement sur service anti-fraude externe; bascule circuit breaker + mode dégradé a restauré le SLA.

**Exemple code (implémentation)**
```java
@Component
public class TraceFilter extends OncePerRequestFilter {
	@Override
	protected void doFilterInternal(HttpServletRequest request,
									HttpServletResponse response,
									FilterChain filterChain)
		throws ServletException, IOException {
		String traceId = Optional.ofNullable(request.getHeader("X-Trace-Id"))
			.orElse(UUID.randomUUID().toString());
		MDC.put("traceId", traceId);
		try {
			filterChain.doFilter(request, response);
		} finally {
			MDC.remove("traceId");
		}
	}
}

@Service
public class CheckoutMetrics {
	private final Counter checkoutSuccess;

	public CheckoutMetrics(MeterRegistry registry) {
		this.checkoutSuccess = registry.counter("checkout.success.total");
	}

	public void markSuccess() {
		checkoutSuccess.increment();
	}
}
```

**Erreurs fréquentes**
- Logs non corrélables entre services.
- Trop de métriques inutiles, pas assez de métriques décisionnelles.

**Relance recruteur probable**
"Comment définis-tu un SLO réaliste pour le checkout ?"

### P0-Q19 - Idempotence API: éviter les doubles paiements/commandes

**Question piège**
"Comment garantis-tu qu’un retry client ne crée pas deux paiements ?"

### Question simple (ou définition)

**Question**
"Idempotence API : éviter les doubles paiements/commandes ?"

**Réponse courte**
"Avec une clé d'idempotence (Idempotency-Key) persistée côté serveur, associée à la requête et au résultat. Les retries renvoient la même réponse sans réexécuter l'opération."

**Réponse senior**
"Idempotence au niveau API + contrainte unique en base. Workflow : check key, lock/create enregistrement, exécuter action une seule fois, stocker statut/réponse. TTL de la clé selon risque métier (paiement plus long que panier). Différencier conflit de payload sous même clé (renvoyer 409). Compléter avec idempotence downstream (PSP/webhooks/events)."

---

**Réponse courte**
Avec une clé d’idempotence (`Idempotency-Key`) persistée côté serveur, associée à la requête et au résultat. Les retries renvoient la même réponse sans réexécuter l’opération.

**Réponse senior**
- Idempotence au niveau API + contrainte unique en base.
- Workflow: check key, lock/create enregistrement, exécuter action une seule fois, stocker statut/réponse.
- TTL de la clé selon risque métier (paiement plus long que panier).
- Différencier conflit de payload sous même clé (renvoyer 409).
- Compléter avec idempotence downstream (PSP/webhooks/events).

**Exemple réel (e-commerce)**
Un utilisateur double-clique “Payer” pendant un timeout réseau. La même clé d’idempotence évite un second débit.

**Exemple code (implémentation)**
```java
@Service
public class PaymentFacade {
	private final IdempotencyRepository idempotencyRepository;

	@Transactional
	public PaymentResponse pay(String idempotencyKey, PaymentCommand command) {
		Optional<IdempotencyRecord> existing = idempotencyRepository.findByKey(idempotencyKey);
		if (existing.isPresent()) {
			return existing.get().toResponse();
		}

		PaymentResponse response = executePayment(command);
		idempotencyRepository.save(new IdempotencyRecord(idempotencyKey, response.status(), response.txId()));
		return response;
	}

	private PaymentResponse executePayment(PaymentCommand command) {
		return new PaymentResponse("APPROVED", UUID.randomUUID().toString());
	}
}
```

**Erreurs fréquentes**
- Stocker seulement la clé sans lier au payload/hash.
- Oublier les webhooks et retries côté fournisseur externe.

**Relance recruteur probable**
"Que fais-tu si deux requêtes avec même clé arrivent exactement en parallèle ?"

### P0-Q20 - System design: checkout scalable et résilient

**Question piège**
"Dessine un checkout qui tient la charge Black Friday et explique les compromis."

### Question simple (ou définition)

**Question**
"System design : checkout scalable et résilient ?"

**Réponse courte**
"Je découpe en services (cart, pricing, inventory, payment, order), j'utilise des patterns de résilience (timeouts, retries, circuit breaker), et une cohérence eventual via outbox/saga pour éviter les transactions distribuées bloquantes."

**Réponse senior**
"Front door : API gateway + rate limiting + auth centralisée. Checkout service orchestre le flux, stock et paiement traités avec idempotence. Outbox pour publier OrderPlaced de façon fiable après commit DB. Saga pour compensation (reserve stock, authorize payment, create order, rollback si échec). Cache sélectif pour catalog/pricing, pas pour états critiques de paiement. Observabilité complète + chaos testing avant pic de charge."

---

**Réponse courte**
Je découpe en services (cart, pricing, inventory, payment, order), j’utilise des patterns de résilience (timeouts, retries, circuit breaker), et une cohérence eventual via outbox/saga pour éviter les transactions distribuées bloquantes.

**Réponse senior**
- Front door: API gateway + rate limiting + auth centralisée.
- Checkout service orchestre le flux, stock et paiement traités avec idempotence.
- Outbox pour publier `OrderPlaced` de façon fiable après commit DB.
- Saga pour compensation (`reserve stock`, `authorize payment`, `create order`, rollback si échec).
- Cache sélectif pour catalog/pricing, pas pour états critiques de paiement.
- Observabilité complète + chaos testing avant pic de charge.

**Exemple réel (e-commerce)**
Pendant Black Friday, découplage commande/paiement par événements a évité l’effondrement en cascade quand le PSP ralentissait.

**Exemple code (implémentation)**
```java
public class CheckoutOrchestrator {

	public CheckoutState execute(CheckoutCommand cmd) {
		try {
			reserveStock(cmd);
			authorizePayment(cmd);
			createOrder(cmd);
			publishOutboxEvent("OrderPlaced", cmd.orderId());
			return CheckoutState.SUCCESS;
		} catch (Exception ex) {
			compensate(cmd);
			return CheckoutState.COMPENSATED;
		}
	}

	private void reserveStock(CheckoutCommand cmd) {}
	private void authorizePayment(CheckoutCommand cmd) {}
	private void createOrder(CheckoutCommand cmd) {}
	private void publishOutboxEvent(String type, String aggregateId) {}
	private void compensate(CheckoutCommand cmd) {}
}
```

**Erreurs fréquentes**
- Tenter un 2PC global entre services HTTP + DB + broker.
- Ignorer les stratégies de dégradation fonctionnelle.

**Relance recruteur probable**
"Comment gères-tu la réconciliation quand un événement Kafka est perdu ou traité deux fois ?"

---

## Pack P0 - Lot 3/4 (10 questions)

### P0-Q21 - G1, ZGC, Shenandoah: quel GC choisir en Java 21 ?

**Question piège**
"Tu choisis quoi entre G1 et ZGC pour un service checkout, et pourquoi ?"

### Question simple (ou définition)

**Question**
"G1, ZGC, Shenandoah : quel GC choisir en Java 21 ?"

**Réponse courte**
"G1 est souvent le choix par défaut robuste. ZGC est pertinent si l'objectif prioritaire est la très faible pause (latence p99/p999) sur gros heaps. Le choix se fait sur métriques de prod-like load."

**Réponse senior**
"G1 : bon compromis throughput/pause, mature, simple à opérer pour la majorité des services. ZGC : pauses très courtes, adapté aux exigences latence strictes et gros tas. Shenandoah : même famille low-pause, dépend de distribution/JDK et de maturité opérationnelle interne. Critères : SLA latence, empreinte mémoire, coût CPU, taille heap, patterns d'allocation. Process senior : baseline G1, observer gc pause, allocation rate, promotion failures, puis A/B contrôlé avec ZGC."

---

**Réponse courte**
G1 est souvent le choix par défaut robuste. ZGC est pertinent si l’objectif prioritaire est la très faible pause (latence p99/p999) sur gros heaps. Le choix se fait sur métriques de prod-like load, pas sur préférence personnelle.

**Réponse senior**
- G1: bon compromis throughput/pause, mature, simple à opérer pour la majorité des services.
- ZGC: pauses très courtes, adapté aux exigences latence strictes et gros tas.
- Shenandoah: même famille low-pause, dépend de la distribution/JDK et de la maturité opérationnelle interne.
- Critères: SLA latence, empreinte mémoire, coût CPU, taille heap, patterns d’allocation.
- Process senior: baseline G1, observer `gc pause`, `allocation rate`, `promotion failures`, puis A/B contrôlé avec ZGC.

**Exemple réel (e-commerce)**
Service pricing avec heap 8 Go et p99 strict: passage G1 vers ZGC a réduit les spikes de latence lors des pics promotionnels.

**Exemple code (implémentation)**
```bash
# Profil standard microservice
JAVA_TOOL_OPTIONS="-Xms2g -Xmx2g -XX:+UseG1GC -XX:MaxGCPauseMillis=200"

# Profil faible latence
JAVA_TOOL_OPTIONS="-Xms4g -Xmx4g -XX:+UseZGC -XX:+ZGenerational"
```

**Erreurs fréquentes**
- Changer de GC sans mesure p95/p99 et sans charge représentative.
- Sur-ajuster 20 options JVM au lieu de corriger le code qui alloue trop.

**Relance recruteur probable**
"Quelles métriques exactes regardes-tu pour conclure qu’un GC est meilleur ?"

### P0-Q22 - Profilage JVM en production: méthode senior

**Question piège**
"Tu suspectes une fuite mémoire en prod, tu fais quoi en premier ?"

### Question simple (ou définition)

**Question**
"Profilage JVM en production : méthode senior ?"

**Réponse courte**
"Je commence par confirmer le symptôme (heap usage, GC pressure, OOM pattern), puis j'utilise JFR, heap dump et thread dump de manière progressive, en minimisant l'impact opérationnel."

**Réponse senior**
"Étape 1 : corréler métriques (heap old gen, pause GC, allocation rate). Étape 2 : capturer JFR court pour identifier hotspots allocation/lock/contention. Étape 3 : heap dump si nécessaire sur instance canary ou fenêtre contrôlée. Étape 4 : analyser reteneurs dominants (dominators), references statiques, caches non bornés. Étape 5 : corriger et valider par test de charge + observabilité continue."

---

**Réponse courte**
Je commence par confirmer le symptôme (heap usage, GC pressure, OOM pattern), puis j’utilise JFR, heap dump et thread dump de manière progressive, en minimisant l’impact opérationnel.

**Réponse senior**
- Étape 1: corréler métriques (heap old gen, pause GC, allocation rate).
- Étape 2: capturer JFR court pour identifier hotspots allocation/lock/contention.
- Étape 3: heap dump si nécessaire sur instance canary ou fenêtre contrôlée.
- Étape 4: analyser reteneurs dominants (dominators), references statiques, caches non bornés.
- Étape 5: corriger et valider par test de charge + observabilité continue.

**Exemple réel (e-commerce)**
Fuite progressive sur service coupons: cache local sans TTL retenait les règles historiques. JFR + heap dump ont identifié une map non bornée.

**Exemple code (implémentation)**
```bash
# Capturer un profil léger
jcmd <pid> JFR.start name=checkout_profile duration=120s filename=checkout.jfr

# Thread dump pour blocages
jcmd <pid> Thread.print -l > threads.txt

# Heap dump (à faire avec précaution)
jcmd <pid> GC.heap_dump checkout.hprof
```

**Erreurs fréquentes**
- Faire un heap dump en plein pic sans plan de mitigation.
- Confondre leak mémoire et simple burst d’allocation temporaire.

**Relance recruteur probable**
"Comment distingues-tu une fuite d’un cache intentionnel mais mal dimensionné ?"

### P0-Q23 - WebClient vs RestTemplate: migration pragmatique

**Question piège**
"RestTemplate est deprecated style, tu migres tout d’un coup vers WebClient ?"

### Question simple (ou définition)

**Question**
"WebClient vs RestTemplate : migration pragmatique ?"

**Réponse courte**
"Non, je migre progressivement selon la valeur métier et le risque. WebClient apporte timeout, backpressure et composition moderne, mais migration big bang augmente le risque de régression."

**Réponse senior**
"Identifier les appels critiques latence/erreur d'abord (paiement, fraude, inventaire). Standardiser policy de timeout/retry/circuit breaker avant migration massive. Encapsuler les clients HTTP derrière des ports pour isoler l'implémentation. Si l'app reste impérative, utiliser WebClient avec conversion contrôlée (block) aux frontières. Observer la saturation des event loops et le pool de connexions."

---

**Réponse courte**
Non, je migre progressivement selon la valeur métier et le risque. WebClient apporte timeout, backpressure et composition moderne, mais migration big bang augmente le risque de régression.

**Réponse senior**
- Identifier les appels critiques latence/erreur d’abord (paiement, fraude, inventaire).
- Standardiser policy de timeout/retry/circuit breaker avant migration massive.
- Encapsuler les clients HTTP derrière des ports pour isoler l’implémentation.
- Si l’app reste impérative, utiliser `WebClient` avec conversion contrôlée (`block`) aux frontières.
- Observer la saturation des event loops et le pool de connexions.

**Exemple réel (e-commerce)**
Migration du client PSP en priorité: meilleure gestion des timeouts et des statuts HTTP anormaux, sans réécrire tout le monolithe.

**Exemple code (implémentation)**
```java
@Configuration
public class HttpClientConfig {
	@Bean
	WebClient pspWebClient(WebClient.Builder builder) {
		return builder
			.baseUrl("https://psp.example")
			.defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
			.build();
	}
}

@Service
public class PspClient {
	private final WebClient webClient;

	public PspClient(WebClient webClient) {
		this.webClient = webClient;
	}

	public PaymentResponse authorize(PaymentRequest request) {
		return webClient.post()
			.uri("/authorize")
			.bodyValue(request)
			.retrieve()
			.bodyToMono(PaymentResponse.class)
			.timeout(Duration.ofSeconds(2))
			.block();
	}
}
```

**Erreurs fréquentes**
- Mélanger réactif et bloquant sans contrôler les threads.
- Migrer sans tests de contrat HTTP.

**Relance recruteur probable**
"Comment détectes-tu un pool de connexions WebClient sous-dimensionné ?"

### P0-Q24 - Resilience4j: retry, circuit breaker, bulkhead, timelimiter

**Question piège**
"Pourquoi un retry mal réglé peut empirer une panne ?"

### Question simple (ou définition)

**Question**
"Resilience4j : retry, circuit breaker, bulkhead, timelimiter ?"

**Réponse courte**
"Un retry agressif amplifie la charge sur une dépendance déjà dégradée. Il faut retries bornés, backoff, jitter, et un circuit breaker pour stopper l'hémorragie."

**Réponse senior**
"Retry seulement sur erreurs transitoires (timeouts, 5xx spécifiques), jamais sur erreurs fonctionnelles. Circuit breaker protège la dépendance et le système appelant. Bulkhead isole les ressources pour éviter qu'une dépendance en panne monopolise tout. Time limiter force des bornes de latence. Le tout doit être piloté par SLO et observé via métriques de résilience."

---

**Réponse courte**
Un retry agressif amplifie la charge sur une dépendance déjà dégradée. Il faut retries bornés, backoff, jitter, et un circuit breaker pour stopper l’hémorragie.

**Réponse senior**
- Retry seulement sur erreurs transitoires (timeouts, 5xx spécifiques), jamais sur erreurs fonctionnelles.
- Circuit breaker protège la dépendance et le système appelant.
- Bulkhead isole les ressources pour éviter qu’une dépendance en panne monopolise tout.
- Time limiter force des bornes de latence.
- Le tout doit être piloté par SLO et observé via métriques de résilience.

**Exemple réel (e-commerce)**
Le service promotions répondait lentement; sans breaker, checkout saturait. Avec breaker + fallback prix de base, conversion maintenue.

**Exemple code (implémentation)**
```java
@Service
public class PromotionClient {

	@CircuitBreaker(name = "promo", fallbackMethod = "fallbackDiscount")
	@Retry(name = "promo")
	@TimeLimiter(name = "promo")
	public CompletableFuture<BigDecimal> fetchDiscountAsync(String sku) {
		return CompletableFuture.supplyAsync(() -> remoteCall(sku));
	}

	private BigDecimal remoteCall(String sku) {
		return new BigDecimal("10.00");
	}

	private CompletableFuture<BigDecimal> fallbackDiscount(String sku, Throwable t) {
		return CompletableFuture.completedFuture(BigDecimal.ZERO);
	}
}
```

**Erreurs fréquentes**
- Retry sans jitter, provoquant des vagues synchronisées.
- Fallback non maîtrisé qui viole des règles métier.

**Relance recruteur probable**
"Quels endpoints ne doivent jamais avoir de fallback automatique ?"

### P0-Q25 - Spring Events sync vs async et pièges transactionnels

**Question piège**
"`@EventListener` est-il transactionnel par défaut ?"

### Question simple (ou définition)

**Question**
"Spring Events sync vs async et pièges transactionnels ?"

**Réponse courte**
"@EventListener est synchrone dans le même thread par défaut. Pour coupler au commit transactionnel, il faut @TransactionalEventListener avec phase explicite."

**Réponse senior**
"Sync listener : simple et immédiat, mais impacte la latence du flux principal. Async listener (@Async) : découple latence, mais nécessite stratégie d'erreur/retry. @TransactionalEventListener(phase = AFTER_COMMIT) : garantit publication après commit DB. Pour événements inter-services, préférer outbox plutôt qu'événement mémoire local. Un senior distingue clairement événement interne applicatif et événement d'intégration."

---

**Réponse courte**
Non. `@EventListener` est synchrone dans le même thread par défaut. Pour coupler au commit transactionnel, il faut `@TransactionalEventListener` avec phase explicite.

**Réponse senior**
- Sync listener: simple et immédiat, mais impacte la latence du flux principal.
- Async listener (`@Async`): découple latence, mais nécessite stratégie d’erreur/retry.
- `@TransactionalEventListener(phase = AFTER_COMMIT)`: garantit publication après commit DB.
- Pour événements inter-services, préférer outbox plutôt qu’événement mémoire local.
- Un senior distingue clairement événement interne applicatif et événement d’intégration.

**Exemple réel (e-commerce)**
Envoi email de confirmation dans la transaction checkout rallongeait p95. Déplacé en `AFTER_COMMIT` asynchrone.

**Exemple code (implémentation)**
```java
public record OrderPlacedEvent(String orderId) {}

@Service
public class OrderService {
	private final ApplicationEventPublisher publisher;

	public OrderService(ApplicationEventPublisher publisher) {
		this.publisher = publisher;
	}

	@Transactional
	public void placeOrder(String orderId) {
		// persist order
		publisher.publishEvent(new OrderPlacedEvent(orderId));
	}
}

@Component
class OrderEventHandlers {
	@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
	public void onOrderPlaced(OrderPlacedEvent event) {
		// enqueue email/notification
	}
}
```

**Erreurs fréquentes**
- Croire qu’un `@EventListener` local est fiable comme un broker.
- Oublier de gérer les erreurs côté listener asynchrone.

**Relance recruteur probable**
"Quand passer d’un event local à Kafka ?"

### P0-Q26 - Outbox avancé: ordering, reprocessing, exactly-once pragmatique

**Question piège**
"Ton outbox garantit exactement-once global ?"

### Question simple (ou définition)

**Question**
"Outbox avancé : ordering, reprocessing, exactly-once pragmatique ?"

**Réponse courte**
"L'outbox garantit publication fiable après commit local. L'exactly-once bout en bout exige idempotence côté consommateur et contrats robustes."

**Réponse senior**
"Écrire l'événement dans la même transaction que l'agrégat métier. Poller/publier en ordre stable (created_at, id) par partition logique. Marquer les events publiés avec retry et DLQ pour erreurs persistantes. Côté consumer : déduplication par eventId/aggregateVersion. Reprocessing contrôlé par fenêtre temporelle et versionnement de schéma."

---

**Réponse courte**
Non, pas globalement. L’outbox garantit publication fiable après commit local. L’exactly-once bout en bout exige idempotence côté consommateur et contrats robustes.

**Réponse senior**
- Écrire l’événement dans la même transaction que l’agrégat métier.
- Poller/publier en ordre stable (`created_at`, `id`) par partition logique.
- Marquer les events publiés avec retry et DLQ pour erreurs persistantes.
- Côté consumer: déduplication par eventId/aggregateVersion.
- Reprocessing contrôlé par fenêtre temporelle et versionnement de schéma.

**Exemple réel (e-commerce)**
Un bug de consumer stock a nécessité replay de 2 heures d’événements outbox sans double décrément grâce à idempotence.

**Exemple code (implémentation)**
```java
@Entity
public class OutboxEvent {
	@Id
	private UUID id;
	private String aggregateId;
	private String type;
	private String payload;
	private Instant createdAt;
	private Instant publishedAt;
}

@Scheduled(fixedDelay = 500)
public void publishBatch() {
	List<OutboxEvent> batch = repository.findTop100ByPublishedAtIsNullOrderByCreatedAtAscIdAsc();
	for (OutboxEvent event : batch) {
		kafkaTemplate.send("order-events", event.getAggregateId(), event.getPayload());
		event.setPublishedAt(Instant.now());
	}
	repository.saveAll(batch);
}
```

**Erreurs fréquentes**
- Publier dans Kafka puis écrire en DB dans un second temps.
- Absence de stratégie de replay/déduplication.

**Relance recruteur probable**
"Comment limites-tu la latence outbox sous charge élevée ?"

### P0-Q27 - Mapping DTO/Entity: éviter l’anémie domaine avec MapStruct

**Question piège**
"Pourquoi mapper directement DTO vers entity peut être dangereux ?"

### Question simple (ou définition)

**Question**
"Mapping DTO/Entity : éviter l'anémie domaine avec MapStruct ?"

**Réponse courte**
"Parce que cela contourne souvent les invariants métier et rend le domaine anémique. Le mapping doit alimenter une API domaine explicite, pas manipuler librement l'état interne."

**Réponse senior**
"DTO est un contrat d'interface, entité domaine représente des règles. MapStruct est utile pour boilerplate, mais les règles métier restent dans le domaine. Éviter setters publics massifs qui autorisent des états invalides. Utiliser des factories/methods métier (order.confirmPayment()), puis persister l'agrégat. Tester les invariants indépendamment de la couche web."

---

**Réponse courte**
Parce que cela contourne souvent les invariants métier et rend le domaine anémique. Le mapping doit alimenter une API domaine explicite, pas manipuler librement l’état interne.

**Réponse senior**
- DTO est un contrat d’interface, entité domaine représente des règles.
- MapStruct est utile pour boilerplate, mais les règles métier restent dans le domaine.
- Éviter setters publics massifs qui autorisent des états invalides.
- Utiliser des factories/methods métier (`order.confirmPayment()`), puis persister l’agrégat.
- Tester les invariants indépendamment de la couche web.

**Exemple réel (e-commerce)**
Un mapping automatique écrasait l’état commande `PAID` vers `PENDING` via un DTO incomplet. Correction par commandes métier explicites.

**Exemple code (implémentation)**
```java
@Mapper(componentModel = "spring")
public interface OrderMapper {
	CreateOrderCommand toCommand(CreateOrderRequest request);
	OrderResponse toResponse(Order order);
}

public class Order {
	private OrderStatus status;

	public static Order create(String customerId) {
		Order order = new Order();
		order.status = OrderStatus.PENDING;
		return order;
	}

	public void confirmPayment() {
		if (status != OrderStatus.PENDING) {
			throw new IllegalStateException("Order is not payable");
		}
		status = OrderStatus.PAID;
	}
}
```

**Erreurs fréquentes**
- Faire du mapping bidirectionnel indiscriminé.
- Exposer l’entité JPA directement au front.

**Relance recruteur probable**
"Comment gères-tu les partial updates sans casser les invariants ?"

### P0-Q28 - Multi-tenant security: isolation stricte des données

**Question piège**
"Comment empêches-tu un tenant A d’accéder aux données du tenant B en cas de bug endpoint ?"

### Question simple (ou définition)

**Question**
"Multi-tenant security : isolation stricte des données ?"

**Réponse courte**
"Je combine isolation au niveau auth (claim tenant), propagation de contexte tenant, et garde-fous persistance (filtres/requêtes tenant-aware). La sécurité ne repose jamais sur le seul controller."

**Réponse senior**
"Extraire tenantId du token signé et le propager en contexte request. Appliquer un filtre global de données (where tenant_id = :tenant). Ajouter contrôles d'autorisation métier sensibles au tenant. Tests de sécurité négatifs systématiques (cross-tenant attempts). Pour cas critiques : envisager séparation physique/schema par tenant."

---

**Réponse courte**
Je combine isolation au niveau auth (claim tenant), propagation de contexte tenant, et garde-fous persistance (filtres/requêtes tenant-aware). La sécurité ne repose jamais sur le seul controller.

**Réponse senior**
- Extraire `tenantId` du token signé et le propager en contexte request.
- Appliquer un filtre global de données (`where tenant_id = :tenant`).
- Ajouter contrôles d’autorisation métier sensibles au tenant.
- Tests de sécurité négatifs systématiques (cross-tenant attempts).
- Pour cas critiques: envisager séparation physique/schema par tenant.

**Exemple réel (e-commerce)**
Marketplace multi-vendeurs: chaque vendeur ne voit que son catalogue, commandes et analytics; audit cross-tenant automatisé à chaque release.

**Exemple code (implémentation)**
```java
@Component
public class TenantContextFilter extends OncePerRequestFilter {
	@Override
	protected void doFilterInternal(HttpServletRequest request,
									HttpServletResponse response,
									FilterChain filterChain)
		throws ServletException, IOException {
		String tenantId = request.getHeader("X-Tenant-Id");
		TenantContext.set(tenantId);
		try {
			filterChain.doFilter(request, response);
		} finally {
			TenantContext.clear();
		}
	}
}

public interface SellerOrderRepository extends JpaRepository<SellerOrder, String> {
	@Query("select o from SellerOrder o where o.tenantId = :tenantId and o.id = :id")
	Optional<SellerOrder> findByTenantAndId(@Param("tenantId") String tenantId, @Param("id") String id);
}
```

**Erreurs fréquentes**
- Faire confiance à un `tenantId` fourni par le client sans le recouper avec l’identité.
- Oublier des endpoints admin/export dans la stratégie multi-tenant.

**Relance recruteur probable**
"Comment gères-tu la migration de modèle single-tenant vers multi-tenant ?"

### P0-Q29 - Indexation DB et plans d’exécution: approche senior API critique

**Question piège**
"La requête est lente. Tu ajoutes un index tout de suite ?"

### Question simple (ou définition)

**Question**
"Indexation DB et plans d'exécution : approche senior API critique ?"

**Réponse courte**
"Je commence par analyser le plan d'exécution, cardinalité, sélectivité et pattern de requête. Un index inutile peut dégrader les écritures et la maintenance."

**Réponse senior**
"Examiner EXPLAIN ANALYZE pour identifier scans coûteux/sorts/hash joins. Vérifier adéquation entre index et prédicats (where, order by, jointures). Favoriser index composés alignés avec les requêtes fréquentes. Mesurer l'impact write amplification et bloat. Réviser périodiquement les index obsolètes selon usage réel."

---

**Réponse courte**
Non. Je commence par analyser le plan d’exécution, cardinalité, sélectivité et pattern de requête. Un index inutile peut dégrader les écritures et la maintenance.

**Réponse senior**
- Examiner `EXPLAIN ANALYZE` pour identifier scans coûteux/sorts/hash joins.
- Vérifier adéquation entre index et prédicats (`where`, `order by`, jointures).
- Favoriser index composés alignés avec les requêtes fréquentes.
- Mesurer l’impact write amplification et bloat.
- Réviser périodiquement les index obsolètes selon usage réel.

**Exemple réel (e-commerce)**
Endpoint historique commandes lent: ajout d’un index composite `(tenant_id, created_at desc)` a divisé le temps de réponse par 8.

**Exemple code (implémentation)**
```sql
EXPLAIN ANALYZE
SELECT id, status, created_at
FROM orders
WHERE tenant_id = 'seller-42'
  AND created_at >= now() - interval '30 days'
ORDER BY created_at DESC
LIMIT 50;

CREATE INDEX idx_orders_tenant_created_at_desc
ON orders (tenant_id, created_at DESC);
```

**Erreurs fréquentes**
- Empiler des index sans stratégie, surtout sur tables à fort write.
- Ignorer la pagination keyset pour gros offsets.

**Relance recruteur probable**
"Comment prouves-tu le gain sans biais cache ?"

### P0-Q30 - System design avancé: inventory reservation at scale

**Question piège**
"Comment éviter les oversells massifs pendant une vente flash ?"

### Question simple (ou définition)

**Question**
"System design avancé : inventory reservation at scale ?"

**Réponse courte**
"Je sépare stock disponible et réservations temporaires avec TTL, j'impose l'idempotence par requête client et je sérialise partiellement les opérations sur les SKU les plus chauds."

**Réponse senior**
"Pattern de réservation : reserve -> confirm -> release avec expiration automatique. Hot SKUs : partitionnement par clé SKU et consommation ordonnée. Idempotence de commande/paiement pour éviter doublons. Reconciliation périodique entre stock source et réservations expirées. Dégradation contrôlée : file d'attente, limitation par utilisateur, anti-bot."

---

**Réponse courte**
Je sépare stock disponible et réservations temporaires avec TTL, j’impose l’idempotence par requête client et je sérialise partiellement les opérations sur les SKU les plus chauds.

**Réponse senior**
- Pattern de réservation: `reserve -> confirm -> release` avec expiration automatique.
- Hot SKUs: partitionnement par clé SKU et consommation ordonnée.
- Idempotence de commande/paiement pour éviter doublons.
- Reconciliation périodique entre stock source et réservations expirées.
- Dégradation contrôlée: file d’attente, limitation par utilisateur, anti-bot.

**Exemple réel (e-commerce)**
Lancement limité sneakers: sans réservation TTL, oversell élevé. Avec réservation 5 minutes + confirmation paiement, oversell réduit drastiquement.

**Exemple code (implémentation)**
```java
public class InventoryReservationService {
	private final ReservationRepository reservationRepository;

	@Transactional
	public Reservation reserve(String sku, String orderId, int qty) {
		int available = loadAvailableForUpdate(sku);
		if (available < qty) {
			throw new IllegalStateException("Insufficient stock");
		}
		decrementAvailable(sku, qty);
		Reservation reservation = new Reservation(orderId, sku, qty, Instant.now().plusSeconds(300));
		reservationRepository.save(reservation);
		return reservation;
	}

	@Transactional
	public void confirm(String orderId) {
		markReservationConfirmed(orderId);
	}

	@Transactional
	public void releaseExpired(String orderId) {
		Reservation reservation = reservationRepository.findExpired(orderId).orElseThrow();
		incrementAvailable(reservation.sku(), reservation.qty());
		reservationRepository.delete(reservation);
	}

	private int loadAvailableForUpdate(String sku) { return 10; }
	private void decrementAvailable(String sku, int qty) {}
	private void incrementAvailable(String sku, int qty) {}
	private void markReservationConfirmed(String orderId) {}
}
```

**Erreurs fréquentes**
- Décrémenter le stock définitif avant certitude de paiement.
- Oublier la libération des réservations expirées.

**Relance recruteur probable**
"Comment dimensionnes-tu ce service pour 50k requêtes/minute sur 3 SKU chauds ?"

---

## Pack P0 - Lot 4/4 (10 questions)

### P0-Q31 - Thread pools: saturation et politique de rejection

**Question piège**
"Que se passe-t-il si ton pool est saturé en prod, et quelle policy choisis-tu ?"

### Question simple (ou définition)

**Question**
"Thread pools : saturation et politique de rejection ?"

**Réponse courte**
"Si le pool est saturé, les tâches s'accumulent ou sont rejetées selon la policy. Le choix (AbortPolicy, CallerRunsPolicy, etc.) dépend du niveau de criticité et du comportement voulu sous surcharge."

**Réponse senior**
"Un pool est un mécanisme de protection de ressources, pas un accélérateur magique. Dimensionnement basé sur type de charge : CPU-bound (proche des coeurs), I/O-bound (plus large mais borné). Queue bornée pour éviter OOM silencieux. CallerRunsPolicy crée un backpressure naturel côté appelant. Instrumenter queue size, active threads, rejected count, latency p95/p99."

---

**Réponse courte**
Si le pool est saturé, les tâches s’accumulent ou sont rejetées selon la policy. Le choix (`AbortPolicy`, `CallerRunsPolicy`, etc.) dépend du niveau de criticité et du comportement voulu sous surcharge.

**Réponse senior**
- Un pool est un mécanisme de protection de ressources, pas un accélérateur magique.
- Dimensionnement basé sur type de charge: CPU-bound (proche des coeurs), I/O-bound (plus large mais borné).
- Queue bornée pour éviter OOM silencieux.
- `CallerRunsPolicy` crée un backpressure naturel côté appelant.
- Instrumenter queue size, active threads, rejected count, latency p95/p99.

**Exemple réel (e-commerce)**
Sur génération de factures, queue non bornée provoquait montée mémoire. Passage à queue bornée + `CallerRunsPolicy` a stabilisé le service.

**Exemple code (implémentation)**
```java
@Bean
public ThreadPoolTaskExecutor invoiceExecutor() {
	ThreadPoolTaskExecutor exec = new ThreadPoolTaskExecutor();
	exec.setCorePoolSize(8);
	exec.setMaxPoolSize(16);
	exec.setQueueCapacity(200);
	exec.setThreadNamePrefix("invoice-");
	exec.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
	exec.initialize();
	return exec;
}
```

**Erreurs fréquentes**
- Queue infinie qui masque la saturation jusqu’au crash.
- Même pool pour tâches hétérogènes critiques/non critiques.

**Relance recruteur probable**
"Comment prouves-tu que ton dimensionnement est correct ?"

### P0-Q32 - Structured Concurrency Java 21: intérêt réel et limites

**Question piège**
"Pourquoi Structured Concurrency est utile si on a déjà `CompletableFuture` ?"

### Question simple (ou définition)

**Question**
"Structured Concurrency Java 21 : intérêt réel et limites ?"

**Réponse courte**
"Structured Concurrency simplifie la gestion de cycle de vie des tâches concurrentes : lancement, annulation, propagation d'erreur et jointure dans un scope unique, plus lisible et plus sûr."

**Réponse senior**
"CompletableFuture peut dériver vers des graphes asynchrones difficiles à raisonner. Structured scopes rendent explicites parent/enfants et cancellation. En orchestration d'appels indépendants, on gagne en robustesse d'annulation si une branche échoue. Reste une API en évolution selon version, donc adoption progressive et encapsulée. Toujours définir des timeouts explicites et des règles de fallback."

---

**Réponse courte**
Structured Concurrency simplifie la gestion de cycle de vie des tâches concurrentes: lancement, annulation, propagation d’erreur et jointure dans un scope unique, plus lisible et plus sûr.

**Réponse senior**
- `CompletableFuture` peut dériver vers des graphes asynchrones difficiles à raisonner.
- Structured scopes rendent explicites parent/enfants et cancellation.
- En orchestration d’appels indépendants, on gagne en robustesse d’annulation si une branche échoue.
- Reste une API en évolution (selon version), donc adoption progressive et encapsulée.
- Toujours définir des timeouts explicites et des règles de fallback.

**Exemple réel (e-commerce)**
Checkout appelle pricing, fraude et shipping estimate en parallèle. Si fraude échoue, les autres appels sont annulés proprement.

**Exemple code (implémentation)**
```java
public CheckoutView buildView(String orderId) throws Exception {
	try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
		var pricing = scope.fork(() -> pricingClient.fetch(orderId));
		var fraud = scope.fork(() -> fraudClient.score(orderId));
		var shipping = scope.fork(() -> shippingClient.estimate(orderId));

		scope.join();
		scope.throwIfFailed();

		return new CheckoutView(pricing.get(), fraud.get(), shipping.get());
	}
}
```

**Erreurs fréquentes**
- Oublier de borner le temps global du scope.
- Mélanger avec des side effects non idempotents sans stratégie de compensation.

**Relance recruteur probable**
"Comment intègres-tu ça avec Spring WebMVC existant ?"

### P0-Q33 - OAuth2 avancé: token exchange, introspection, audiences

**Question piège**
"Ton API reçoit un token valide mais avec mauvaise audience. Tu fais quoi ?"

### Question simple (ou définition)

**Question**
"OAuth2 avancé : token exchange, introspection, audiences ?"

**Réponse courte**
"Je le rejette. Un token doit être valide cryptographiquement et contextuellement, notamment aud pour la ressource cible."

**Réponse senior**
"Validation JWT = signature + claims (iss, aud, exp, nbf, scope). Token exchange utile pour délégation inter-services avec périmètre réduit. Introspection pertinente pour tokens opaques ou révocation centralisée. Audiences multiples : documenter clairement quelles APIs acceptent quels aud. Modèle zero trust : chaque hop revalide les contraintes, pas de confiance implicite intra-réseau."

---

**Réponse courte**
Je le rejette. Un token doit être valide cryptographiquement et contextuellement, notamment `aud` pour la ressource cible.

**Réponse senior**
- Validation JWT = signature + claims (`iss`, `aud`, `exp`, `nbf`, `scope`).
- Token exchange utile pour délégation inter-services avec périmètre réduit.
- Introspection pertinente pour tokens opaques ou révocation centralisée.
- Audiences multiples: documenter clairement quelles APIs acceptent quels `aud`.
- Modèle zero trust: chaque hop revalide les contraintes, pas de confiance implicite intra-réseau.

**Exemple réel (e-commerce)**
Un token destiné à `catalog-api` était réutilisé vers `payment-api`; rejet par validation audience a évité une escalade de privilèges.

**Exemple code (implémentation)**
```java
@Bean
JwtDecoder jwtDecoder() {
	NimbusJwtDecoder decoder = NimbusJwtDecoder.withJwkSetUri("https://idp.example/.well-known/jwks.json").build();
	OAuth2TokenValidator<Jwt> withIssuer = JwtValidators.createDefaultWithIssuer("https://idp.example");
	OAuth2TokenValidator<Jwt> audienceValidator = jwt -> {
		if (jwt.getAudience().contains("payment-api")) {
			return OAuth2TokenValidatorResult.success();
		}
		return OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "Invalid audience", null));
	};
	decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(withIssuer, audienceValidator));
	return decoder;
}
```

**Erreurs fréquentes**
- Vérifier uniquement la signature et ignorer le contexte.
- Propager le token utilisateur brut entre services sans réduction de scope.

**Relance recruteur probable**
"Quand préfères-tu introspection plutôt que JWT local validation ?"

### P0-Q34 - CORS, CSRF, SameSite: SPA Angular + API Spring Security

**Question piège**
"Si ton front Angular appelle ton API avec cookies, CSRF est-il encore utile ?"

### Question simple (ou définition)

**Question**
"CORS, CSRF, SameSite : SPA Angular + API Spring Security ?"

**Réponse courte**
"Oui, si l'auth repose sur cookies/session, la protection CSRF reste nécessaire. Avec bearer token en header Authorization, le risque CSRF est différent mais d'autres protections restent requises."

**Réponse senior**
"CORS contrôle quels origins peuvent appeler l'API depuis navigateur, ce n'est pas un mécanisme d'auth. CSRF protège les requêtes state-changing avec authentification implicite par cookie. SameSite réduit certains vecteurs cross-site mais ne remplace pas une stratégie complète. Pour SPA : privilégier access token court en mémoire sécurisée + refresh maîtrisé, ou BFF. Toujours durcir cookies (HttpOnly, Secure, SameSite)."

---

**Réponse courte**
Oui, si l’auth repose sur cookies/session, la protection CSRF reste nécessaire. Avec bearer token en header Authorization, le risque CSRF est différent mais d’autres protections restent requises.

**Réponse senior**
- CORS contrôle quels origins peuvent appeler l’API depuis navigateur, ce n’est pas un mécanisme d’auth.
- CSRF protège les requêtes state-changing avec authentification implicite par cookie.
- SameSite réduit certains vecteurs cross-site mais ne remplace pas une stratégie complète.
- Pour SPA: privilégier access token court en mémoire sécurisée + refresh maîtrisé, ou BFF.
- Toujours durcir cookies (`HttpOnly`, `Secure`, `SameSite`) si cookies utilisés.

**Exemple réel (e-commerce)**
Backoffice vendeur en cookie session: activation CSRF + SameSite + origin strict a bloqué des tentatives de requêtes forgées.

**Exemple code (implémentation)**
```java
@Bean
SecurityFilterChain security(HttpSecurity http) throws Exception {
	return http
		.cors(cors -> cors.configurationSource(request -> {
			CorsConfiguration c = new CorsConfiguration();
			c.setAllowedOrigins(List.of("https://app.marketplace.com"));
			c.setAllowedMethods(List.of("GET", "POST", "PATCH", "DELETE"));
			c.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-CSRF-TOKEN"));
			c.setAllowCredentials(true);
			return c;
		}))
		.csrf(csrf -> csrf.csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()))
		.build();
}
```

**Erreurs fréquentes**
- Mettre `allowedOrigins = *` avec credentials.
- Désactiver CSRF sans comprendre le mode d’auth effectif.

**Relance recruteur probable**
"Comment sécuriser proprement un refresh token dans une SPA ?"

### P0-Q35 - Secrets management: rotation et chiffrement

**Question piège**
"Tu stockes les secrets où et comment tu gères la rotation sans downtime ?"

### Question simple (ou définition)

**Question**
"Secrets management : rotation et chiffrement ?"

**Réponse courte**
"Jamais en dur dans le code. Je stocke les secrets dans un gestionnaire dédié (Vault/KMS/secret manager), avec rotation périodique et mécanisme de reload progressif."

**Réponse senior**
"Principes : least privilege, audit trail, rotation automatique, chiffrement au repos et en transit. Injection des secrets via environnement/volume sécurisé ou provider runtime. Rotation blue/green ou double validité temporaire (old+new) pour éviter coupure. Redaction stricte dans logs et traces. Scanner CI pour détecter fuite de secrets dans dépôt."

---

**Réponse courte**
Jamais en dur dans le code. Je stocke les secrets dans un gestionnaire dédié (Vault/KMS/secret manager), avec rotation périodique et mécanisme de reload progressif.

**Réponse senior**
- Principes: least privilege, audit trail, rotation automatique, chiffrement au repos et en transit.
- Injection des secrets via environnement/volume sécurisé ou provider runtime.
- Rotation blue/green ou double validité temporaire (`old+new`) pour éviter coupure.
- Redaction stricte dans logs et traces.
- Scanner CI pour détecter fuite de secrets dans dépôt.

**Exemple réel (e-commerce)**
Rotation des credentials DB sans interruption: application accepte ancien et nouveau secret pendant fenêtre de transition.

**Exemple code (implémentation)**
```java
@ConfigurationProperties(prefix = "payment")
public record PaymentSecrets(String apiKey, String apiSecret) {}

@Bean
public PaymentClient paymentClient(PaymentSecrets secrets) {
	return new PaymentClient(secrets.apiKey(), secrets.apiSecret());
}
```

**Erreurs fréquentes**
- Conserver des secrets dans `application.yml` versionné.
- Rotation manuelle non testée, provoquant incident lors d’expiration.

**Relance recruteur probable**
"Comment prouves-tu la conformité et l’auditabilité des accès secrets ?"

### P0-Q36 - API versioning: compatibilité backward en production

**Question piège**
"Tu préfères versionner par URL, header ou media type ?"

### Question simple (ou définition)

**Question**
"API versioning : compatibilité backward en production ?"

**Réponse courte**
"Je choisis une stratégie simple et cohérente avec l'écosystème. Souvent URL versioning pour clarté externe, combiné à une politique stricte de backward compatibility et de dépréciation."

**Réponse senior**
"Le vrai sujet n'est pas le format de version, mais la gouvernance d'évolution. Règles : ajout non breaking autorisé, suppression/changement sémantique sous nouvelle version. Communiquer deprecation et date de sunset. Contrats validés par tests consommateurs (consumer-driven contract). Garder une fenêtre de coexistence raisonnable pour migration clients."

---

**Réponse courte**
Je choisis une stratégie simple et cohérente avec l’écosystème. Souvent URL versioning pour clarté externe, combiné à une politique stricte de backward compatibility et de dépréciation.

**Réponse senior**
- Le vrai sujet n’est pas le format de version, mais la gouvernance d’évolution.
- Règles: ajout non breaking autorisé, suppression/changement sémantique sous nouvelle version.
- Communiquer `deprecation` et date de sunset.
- Contrats validés par tests consommateurs (consumer-driven contract).
- Garder une fenêtre de coexistence raisonnable pour migration clients.

**Exemple réel (e-commerce)**
Passage de `discount` simple à structure complexe: exposé en v2 sans casser les apps mobiles legacy.

**Exemple code (implémentation)**
```java
@RestController
public class ProductController {

	@GetMapping("/api/v1/products/{id}")
	public ProductV1 getV1(@PathVariable String id) {
		return new ProductV1(id, "Sneaker", "10%");
	}

	@GetMapping("/api/v2/products/{id}")
	public ProductV2 getV2(@PathVariable String id) {
		return new ProductV2(id, "Sneaker", new Discount("PERCENT", 10));
	}
}
```

**Erreurs fréquentes**
- Casser la sémantique sans changer de version.
- Supporter trop de versions sans politique de retrait.

**Relance recruteur probable**
"Comment testes-tu la non-régression contrat avec le front Angular ?"

### P0-Q37 - Feature flags: rollout progressif et kill switch

**Question piège**
"Pourquoi un feature flag mal géré peut augmenter ta dette technique ?"

### Question simple (ou définition)

**Question**
"Feature flags : rollout progressif et kill switch ?"

**Réponse courte**
"Parce que les flags non nettoyés multiplient les chemins de code, complexifient les tests et créent des comportements imprévisibles. Un flag doit avoir un propriétaire, une durée de vie, et un plan de retrait."

**Réponse senior**
"Types : release, ops, experiment, permission flags. Rollout progressif par segment (tenant, pays, pourcentage trafic). Kill switch pour couper rapidement une feature dégradante. Observabilité dédiée par flag (erreurs, conversion, latence). Cleanup systématique après stabilisation."

---

**Réponse courte**
Parce que les flags non nettoyés multiplient les chemins de code, complexifient les tests et créent des comportements imprévisibles. Un flag doit avoir un propriétaire, une durée de vie, et un plan de retrait.

**Réponse senior**
- Types: release, ops, experiment, permission flags.
- Rollout progressif par segment (tenant, pays, pourcentage trafic).
- Kill switch pour couper rapidement une feature dégradante.
- Observabilité dédiée par flag (erreurs, conversion, latence).
- Cleanup systématique après stabilisation.

**Exemple réel (e-commerce)**
Nouveau moteur promo déployé à 5%, puis 25%, puis 100%. Kill switch activé lors d’une anomalie de calcul pour limiter l’impact.

**Exemple code (implémentation)**
```java
@Service
public class PricingService {
	private final FeatureFlagService flags;

	public PricingService(FeatureFlagService flags) {
		this.flags = flags;
	}

	public BigDecimal computePrice(String sku, String tenantId) {
		if (flags.isEnabled("promo-engine-v2", tenantId)) {
			return computeWithV2(sku);
		}
		return computeWithV1(sku);
	}

	private BigDecimal computeWithV1(String sku) { return new BigDecimal("99.90"); }
	private BigDecimal computeWithV2(String sku) { return new BigDecimal("89.90"); }
}
```

**Erreurs fréquentes**
- Mettre des flags dans toutes les couches sans stratégie.
- Oublier les tests pour combinaisons ON/OFF.

**Relance recruteur probable**
"Comment éviter l’explosion combinatoire des scénarios de test ?"

### P0-Q38 - Test pyramide Spring Boot: équilibre unitaires/intégration/end-to-end

**Question piège**
"Pourquoi tes tests d’intégration seuls ne suffisent pas ?"

### Question simple (ou définition)

**Question**
"Test pyramide Spring Boot : équilibre unitaires/intégration/end-to-end ?"

**Réponse courte**
"Les tests d'intégration sont utiles mais plus lents et plus coûteux à maintenir. Une pyramide saine garde beaucoup de tests unitaires rapides, des tests d'intégration ciblés, et peu d'end-to-end critiques."

**Réponse senior**
"Unitaires : feedback rapide, logique métier isolée. Intégration : vérifier wiring Spring, DB, messaging, sécurité. E2E : valider parcours utilisateur critique bout en bout. Contrats API pour synchronisation front/back. Flaky tests doivent être traités comme incidents de qualité, pas ignorés."

---

**Réponse courte**
Les tests d’intégration sont utiles mais plus lents et plus coûteux à maintenir. Une pyramide saine garde beaucoup de tests unitaires rapides, des tests d’intégration ciblés, et peu d’end-to-end critiques.

**Réponse senior**
- Unitaires: feedback rapide, logique métier isolée.
- Intégration: vérifier wiring Spring, DB, messaging, sécurité.
- E2E: valider parcours utilisateur critique bout en bout.
- Contrats API pour synchronisation front/back.
- Flaky tests doivent être traités comme incidents de qualité, pas ignorés.

**Exemple réel (e-commerce)**
Les règles de remise ont été sécurisées par 200 tests unitaires rapides, puis 20 tests intégration DB/REST, et 5 parcours E2E checkout.

**Exemple code (implémentation)**
```java
@ExtendWith(MockitoExtension.class)
class DiscountServiceTest {
	@Mock private CampaignRepository campaignRepository;
	@InjectMocks private DiscountService discountService;

	@Test
	void shouldApplyCampaignDiscount() {
		when(campaignRepository.findActive("SKU-1")).thenReturn(Optional.of(new Campaign("10PCT")));
		BigDecimal price = discountService.apply("SKU-1", new BigDecimal("100"));
		assertThat(price).isEqualByComparingTo("90");
	}
}
```

**Erreurs fréquentes**
- Trop de `@SpringBootTest` pour tester une simple méthode pure.
- Ne pas tester les chemins d’erreur et les timeouts.

**Relance recruteur probable**
"Quel ratio cible entre tests unitaires et intégration dans ton contexte ?"

### P0-Q39 - Testcontainers avancé: DB + Kafka + dépendances externes

**Question piège**
"Pourquoi Testcontainers est préférable à une base locale partagée entre développeurs ?"

### Question simple (ou définition)

**Question**
"Testcontainers avancé : DB + Kafka + dépendances externes ?"

**Réponse courte**
"Testcontainers fournit des environnements isolés, reproductibles et proches de la prod dans CI. Cela réduit les effets "ça marche chez moi"."

**Réponse senior**
"En intégration, dépendances réelles > mocks excessifs pour comportements infrastructure. DB/Kafka containerisés garantissent version cohérente en local et CI. Démarrage partagé et réutilisation optimisent le temps de test. Coupler avec WireMock pour simuler API externes instables. Garder ces tests ciblés, pas toute la suite."

---

**Réponse courte**
Testcontainers fournit des environnements isolés, reproductibles et proches de la prod dans CI. Cela réduit les effets “ça marche chez moi”.

**Réponse senior**
- En intégration, dépendances réelles > mocks excessifs pour comportements infrastructure.
- DB/Kafka containerisés garantissent version cohérente en local et CI.
- Démarrage partagé et réutilisation optimisent le temps de test.
- Coupler avec WireMock pour simuler API externes instables.
- Garder ces tests ciblés, pas toute la suite.

**Exemple réel (e-commerce)**
Un bug de sérialisation Kafka n’apparaissait pas en mocks. Testcontainers Kafka l’a révélé avant production.

**Exemple code (implémentation)**
```java
@Testcontainers
@SpringBootTest
class OrderIntegrationTest {

	@Container
	static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

	@Container
	static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:7.6.1"));

	@DynamicPropertySource
	static void properties(DynamicPropertyRegistry registry) {
		registry.add("spring.datasource.url", postgres::getJdbcUrl);
		registry.add("spring.datasource.username", postgres::getUsername);
		registry.add("spring.datasource.password", postgres::getPassword);
		registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
	}
}
```

**Erreurs fréquentes**
- Lancer trop de containers par test et exploser le temps CI.
- Ne pas figer les versions d’images.

**Relance recruteur probable**
"Comment gardes-tu la suite d’intégration sous 10 minutes en CI ?"

### P0-Q40 - System design final: architecture cible entretien senior

**Question piège**
"Propose une architecture complète marketplace robuste, puis donne les compromis."

### Question simple (ou définition)

**Question**
"System design final : architecture cible entretien senior ?"

**Réponse courte**
"Je propose une architecture orientée domaines (catalog, cart, checkout, payment, inventory, order), API gateway, événements via Kafka, cohérence locale + outbox/saga, observabilité et sécurité zero trust. Les compromis : complexité opérationnelle vs scalabilité/résilience."

**Réponse senior**
"Domain-driven split pour limiter couplage et clarifier ownership. Synchrone pour requêtes utilisateur critiques, asynchrone pour propagation/analytics. Résilience : retries bornés, breakers, bulkheads, timeouts. Data : base par service, indexation métier, CDC/outbox. Sécurité : OAuth2/JWT, contrôle method-level, multi-tenant isolation. Opérations : SLOs, tracing, canary deployment, disaster recovery."

---

**Réponse courte**
Je propose une architecture orientée domaines (catalog, cart, checkout, payment, inventory, order), API gateway, événements via Kafka, cohérence locale + outbox/saga, observabilité et sécurité zero trust. Les compromis: complexité opérationnelle vs scalabilité/résilience.

**Réponse senior**
- Domain-driven split pour limiter couplage et clarifier ownership.
- Synchrone pour requêtes utilisateur critiques, asynchrone pour propagation/analytics.
- Résilience: retries bornés, breakers, bulkheads, timeouts.
- Data: base par service, indexation métier, CDC/outbox.
- Sécurité: OAuth2/JWT, contrôle method-level, multi-tenant isolation.
- Opérations: SLOs, tracing, canary deployment, disaster recovery.

**Exemple réel (e-commerce)**
Marketplace multi-pays: architecture événementielle a permis d’ajouter un nouveau pays sans impacter le coeur checkout.

**Exemple code (implémentation)**
```java
public class CheckoutApplicationService {
	private final InventoryPort inventory;
	private final PaymentPort payment;
	private final OrderPort order;
	private final OutboxPort outbox;

	public CheckoutResult checkout(CheckoutCommand command) {
		Reservation reservation = inventory.reserve(command.items());
		PaymentDecision decision = payment.authorize(command.payment());
		if (decision instanceof Rejected) {
			inventory.release(reservation.id());
			return CheckoutResult.rejected("PAYMENT_REJECTED");
		}
		OrderId orderId = order.create(command, reservation.id());
		outbox.save("OrderPlaced", orderId.value());
		return CheckoutResult.accepted(orderId.value());
	}
}
```

**Erreurs fréquentes**
- Couplage fort entre services via appels synchrones en chaîne profonde.
- Absence de stratégie de compensation et de réconciliation.

**Relance recruteur probable**
"Si Kafka est indisponible 20 minutes, que se passe-t-il précisément ?"

---

## Pack P1-A - Lot 1/2 (10 questions)

### P1A-Q41 - Hexagonal architecture: anti-patterns les plus fréquents

**Question piège**
"Ton projet est hexagonal sur le papier. Comment détectes-tu qu’il ne l’est pas en réalité ?"

### Question simple (ou définition)

**Question**
"Hexagonal architecture : anti-patterns les plus fréquents ?"

**Réponse courte**
"Je vérifie les dépendances réelles : si le domaine connaît Spring/JPA/HTTP, ou si les adapters orchestrent le métier, l'architecture est hexagonale de nom seulement."

**Réponse senior**
"Signal faible : classes domaine annotées framework partout. Signal fort : logique métier dans controllers/repositories. Port entrants/sortants mal définis, interfaces créées sans ownership métier. Tests unitaires impossibles sans contexte Spring complet. Correction progressive : extraire use cases, isoler domaine, pousser infra en périphérie."

---

**Réponse courte**
Je vérifie les dépendances réelles: si le domaine connaît Spring/JPA/HTTP, ou si les adapters orchestrent le métier, l’architecture est hexagonale de nom seulement.

**Réponse senior**
- Signal faible: classes domaine annotées framework partout.
- Signal fort: logique métier dans controllers/repositories.
- Port entrants/sortants mal définis, interfaces créées sans ownership métier.
- Tests unitaires impossibles sans contexte Spring complet.
- Correction progressive: extraire use cases, isoler domaine, pousser infra en périphérie.

**Exemple réel (e-commerce)**
Le moteur promotions dépendait directement d’un repository JPA. Extraction vers un port `PromotionPolicyPort` a rendu la logique testable et portable.

**Exemple code (implémentation)**
```java
public interface PromotionPolicyPort {
	Optional<PromotionPolicy> findForSku(String sku);
}

public class PriceCalculator {
	private final PromotionPolicyPort promotionPolicyPort;

	public PriceCalculator(PromotionPolicyPort promotionPolicyPort) {
		this.promotionPolicyPort = promotionPolicyPort;
	}

	public BigDecimal compute(String sku, BigDecimal basePrice) {
		return promotionPolicyPort.findForSku(sku)
			.map(policy -> policy.apply(basePrice))
			.orElse(basePrice);
	}
}
```

**Erreurs fréquentes**
- Créer des ports pour tout sans valeur métier.
- Garder des dépendances transverses implicites via utilitaires statiques.

**Relance recruteur probable**
"Comment migrer vers hexagonal sans réécriture big bang ?"

### P1A-Q42 - SOLID en contexte Spring: quand déroger intelligemment

**Question piège**
"SOLID est-il absolu ? Donne un cas où tu déroges volontairement."

### Question simple (ou définition)

**Question**
"SOLID en contexte Spring : quand déroger intelligemment ?"

**Réponse courte**
"SOLID guide, pas dogme. Je peux déroger localement si le coût de complexité dépasse le bénéfice, en gardant la décision explicite et réversible."

**Réponse senior**
"SRP : parfois une orchestration "fat service" est acceptable temporairement sous deadline, avec plan de découpage. OCP : extension excessive peut créer abstraction prématurée. DIP : utile pour frontières externes; inutile d'interfacer toutes classes internes triviales. LSP/ISP : vérifier surtout dans hiérarchies de clients externes. Un senior documente le trade-off, pose des garde-fous tests et fixe une dette planifiée."

---

**Réponse courte**
SOLID guide, pas dogme. Je peux déroger localement si le coût de complexité dépasse le bénéfice, en gardant la décision explicite et réversible.

**Réponse senior**
- SRP: parfois une orchestration “fat service” est acceptable temporairement sous deadline, avec plan de découpage.
- OCP: extension excessive peut créer abstraction prématurée.
- DIP: utile pour frontières externes; inutile d’interfacer toutes classes internes triviales.
- LSP/ISP: vérifier surtout dans hiérarchies de clients externes.
- Un senior documente le trade-off, pose des garde-fous tests et fixe une dette planifiée.

**Exemple réel (e-commerce)**
Service checkout temporairement centralisé durant migration PSP. Refactor prévu en 2 sprints après stabilisation production.

**Exemple code (implémentation)**
```java
@Service
public class CheckoutService {
	// Couplage temporaire accepté pendant migration encadrée
	private final LegacyPaymentGateway legacy;
	private final NewPaymentGateway modern;

	public CheckoutService(LegacyPaymentGateway legacy, NewPaymentGateway modern) {
		this.legacy = legacy;
		this.modern = modern;
	}

	public PaymentResult pay(PaymentCommand cmd, boolean useNew) {
		return useNew ? modern.pay(cmd) : legacy.pay(cmd);
	}
}
```

**Erreurs fréquentes**
- Justifier n’importe quelle dette au nom du pragmatisme.
- Ne jamais revenir sur un compromis temporaire.

**Relance recruteur probable**
"Comment décides-tu qu’un compromis doit être remboursé maintenant ?"

### P1A-Q43 - KISS vs DRY: arbitrage produit rapide

**Question piège**
"Tu dupliques du code pour aller vite. C’est acceptable ?"

### Question simple (ou définition)

**Question**
"KISS vs DRY : arbitrage produit rapide ?"

**Réponse courte**
"Oui, parfois. J'accepte une duplication locale si elle réduit la complexité immédiate et que l'abstraction n'est pas encore claire. Je refactorise quand le pattern se stabilise."

**Réponse senior**
"DRY excessif trop tôt crée des abstractions fragiles. KISS privilégie la lisibilité et le coût de changement bas. Règle pratique : "rule of three" avant extraction générique. Dupliquer du code métier critique sans alignement peut diverger dangereusement. Choix guidé par fréquence de changement et risque de divergence."

---

**Réponse courte**
Oui, parfois. J’accepte une duplication locale si elle réduit la complexité immédiate et que l’abstraction n’est pas encore claire. Je refactorise quand le pattern se stabilise.

**Réponse senior**
- DRY excessif trop tôt crée des abstractions fragiles.
- KISS privilégie la lisibilité et le coût de changement bas.
- Règle pratique: “rule of three” avant extraction générique.
- Dupliquer du code métier critique sans alignement peut diverger dangereusement.
- Choix guidé par fréquence de changement et risque de divergence.

**Exemple réel (e-commerce)**
Deux flux promo proches mais pas identiques. Fusion prématurée avait introduit des bugs pricing; retour à deux implémentations simples puis abstraction ciblée après stabilisation.

**Exemple code (implémentation)**
```java
public BigDecimal computeCartPromo(BigDecimal total) {
	if (total.compareTo(new BigDecimal("100")) >= 0) {
		return total.multiply(new BigDecimal("0.90"));
	}
	return total;
}

public BigDecimal computeShippingPromo(BigDecimal shippingFee) {
	if (shippingFee.compareTo(new BigDecimal("10")) >= 0) {
		return shippingFee.multiply(new BigDecimal("0.80"));
	}
	return shippingFee;
}
```

**Erreurs fréquentes**
- Dupliquer sans ticket de convergence future.
- Forcer un framework interne pour supprimer 10 lignes.

**Relance recruteur probable**
"Quels signaux déclenchent la refactorisation DRY ?"

### P1A-Q44 - DDD stratégique: bounded contexts et context map

**Question piège**
"Comment choisis-tu les bounded contexts sans tomber dans un découpage technique ?"

### Question simple (ou définition)

**Question**
"DDD stratégique : bounded contexts et context map ?"

**Réponse courte**
"Je pars du langage métier et des capacités business, pas des tables ou frameworks. Un bounded context encapsule un modèle cohérent avec ses règles et son vocabulaire propre."

**Réponse senior**
"Identifier les sous-domaines core/support/generic. Clarifier ownership, invariants, cadence de changement. Établir context map : upstream/downstream, ACL, conformist, published language. Réduire les traductions ambiguës entre contexts. Les frontières évoluent avec l'organisation et la charge produit."

---

**Réponse courte**
Je pars du langage métier et des capacités business, pas des tables ou frameworks. Un bounded context encapsule un modèle cohérent avec ses règles et son vocabulaire propre.

**Réponse senior**
- Identifier les sous-domaines core/support/generic.
- Clarifier ownership, invariants, cadence de changement.
- Établir context map: upstream/downstream, ACL, conformist, published language.
- Réduire les traductions ambiguës entre contexts.
- Les frontières évoluent avec l’organisation et la charge produit.

**Exemple réel (e-commerce)**
`Catalog`, `Pricing`, `Checkout`, `Fulfillment` séparés: le terme “availability” diffère entre stock temps réel et promesse de livraison.

**Exemple code (implémentation)**
```java
// Pricing context language
public record Money(BigDecimal amount, String currency) {}
public record PriceQuote(String sku, Money finalPrice) {}

// Checkout context language
public record CheckoutLine(String sku, int qty, BigDecimal unitPrice) {}
public record CheckoutSummary(BigDecimal total, String currency) {}

// ACL translation
public class PricingAcl {
	public CheckoutLine toCheckoutLine(PriceQuote quote, int qty) {
		return new CheckoutLine(quote.sku(), qty, quote.finalPrice().amount());
	}
}
```

**Erreurs fréquentes**
- Un seul modèle “universel” partagé partout.
- Contexts alignés sur organigramme temporaire au lieu du métier.

**Relance recruteur probable**
"Comment gères-tu un conflit de vocabulaire entre deux équipes ?"

### P1A-Q45 - DDD tactique: aggregate, entity, value object

**Question piège**
"Pourquoi tout ne doit pas être un aggregate root ?"

### Question simple (ou définition)

**Question**
"DDD tactique : aggregate, entity, value object ?"

**Réponse courte**
"Parce qu'un aggregate porte une frontière de cohérence transactionnelle. Si tu en crées trop grands ou partout, tu dégrades performance et évolutivité."

**Réponse senior**
"Aggregate root protège les invariants internes. Entity : identité propre et cycle de vie. Value object : immuable, égalité par valeur, excellent pour concepts métier. Relations inter-aggregates via identifiants, pas navigation objet profonde. Transactions courtes à l'intérieur d'un aggregate, cohérence eventual entre aggregates."

---

**Réponse courte**
Parce qu’un aggregate porte une frontière de cohérence transactionnelle. Si tu en crées trop grands ou partout, tu dégrades performance et évolutivité.

**Réponse senior**
- Aggregate root protège les invariants internes.
- Entity: identité propre et cycle de vie.
- Value object: immuable, égalité par valeur, excellent pour concepts métier.
- Relations inter-aggregates via identifiants, pas navigation objet profonde.
- Transactions courtes à l’intérieur d’un aggregate, cohérence eventual entre aggregates.

**Exemple réel (e-commerce)**
`Order` aggregate inclut lignes et statut. `Customer` reste un autre aggregate référencé par `customerId`, évitant un mega-aggregate.

**Exemple code (implémentation)**
```java
public record OrderId(String value) {}
public record Money(BigDecimal amount, String currency) {}

public class Order {
	private final OrderId id;
	private final List<OrderLine> lines;
	private OrderStatus status;

	public Order(OrderId id, List<OrderLine> lines) {
		this.id = id;
		this.lines = new ArrayList<>(lines);
		this.status = OrderStatus.PENDING;
	}

	public void markPaid() {
		if (status != OrderStatus.PENDING) {
			throw new IllegalStateException("Invalid transition");
		}
		status = OrderStatus.PAID;
	}
}
```

**Erreurs fréquentes**
- Aggregate trop large couvrant plusieurs responsabilités.
- Value objects mutables et non validés.

**Relance recruteur probable**
"Comment choisis-tu la taille d’un aggregate en pratique ?"

### P1A-Q46 - TDD senior: outside-in vs inside-out

**Question piège**
"Tu démarres par quel test et pourquoi ?"

### Question simple (ou définition)

**Question**
"TDD senior : outside-in vs inside-out ?"

**Réponse courte**
"Je choisis selon l'incertitude principale. Outside-in pour sécuriser le comportement métier visible; inside-out pour explorer un algo complexe interne."

**Réponse senior**
"Outside-in : partir du cas d'usage/contrat, pousser la conception par les frontières. Inside-out : utile pour composants techniques délicats (parser, moteur tarifaire). TDD n'est pas seulement tester, c'est piloter le design. Maintenir boucle rouge-vert-refactor rapide. Éviter les mocks excessifs qui figent l'implémentation."

---

**Réponse courte**
Je choisis selon l’incertitude principale. Outside-in pour sécuriser le comportement métier visible; inside-out pour explorer un algo complexe interne.

**Réponse senior**
- Outside-in: partir du cas d’usage/contrat, pousser la conception par les frontières.
- Inside-out: utile pour composants techniques délicats (parser, moteur tarifaire).
- TDD n’est pas seulement tester, c’est piloter le design.
- Maintenir boucle rouge-vert-refactor rapide.
- Éviter les mocks excessifs qui figent l’implémentation.

**Exemple réel (e-commerce)**
Pour checkout, outside-in a clarifié le flux métier; pour calcul taxes multi-régions, inside-out a permis d’isoler les règles mathématiques.

**Exemple code (implémentation)**
```java
class CheckoutUseCaseTest {

	@Test
	void shouldRejectCheckoutWhenPaymentFails() {
		PaymentPort payment = cmd -> new Rejected("DECLINED");
		InventoryPort inventory = items -> new Reservation("r-1");
		OrderPort orders = (cmd, reservationId) -> new OrderId("o-1");
		OutboxPort outbox = (type, id) -> {};

		CheckoutApplicationService service = new CheckoutApplicationService(inventory, payment, orders, outbox);
		CheckoutResult result = service.checkout(CheckoutCommand.sample());

		assertThat(result.status()).isEqualTo("REJECTED");
	}
}
```

**Erreurs fréquentes**
- Écrire des tests trop couplés aux détails internes.
- Oublier la phase refactor après vert.

**Relance recruteur probable**
"Comment gères-tu les tests quand l’interface n’est pas encore claire ?"

### P1A-Q47 - Clean Architecture: règle de dépendance directionnelle

**Question piège**
"Comment vérifies-tu que les dépendances vont bien de l’extérieur vers l’intérieur ?"

### Question simple (ou définition)

**Question**
"Clean Architecture : règle de dépendance directionnelle ?"

**Réponse courte**
"Je structure les modules et impose des règles de dépendance (build/lint/arch tests). Le domaine ne dépend jamais de frameworks ou adapters."

**Réponse senior**
"Couches : domain, application, infrastructure, interface. Ports définis côté application/domaine, implémentés en infrastructure. Éviter import croisé accidentel via règles d'architecture automatisées. Les DTO web ne traversent pas jusqu'au domaine. Les tests d'architecture deviennent un garde-fou d'équipe."

---

**Réponse courte**
Je structure les modules et impose des règles de dépendance (build/lint/arch tests). Le domaine ne dépend jamais de frameworks ou adapters.

**Réponse senior**
- Couches: domain, application, infrastructure, interface.
- Ports définis côté application/domaine, implémentés en infrastructure.
- Éviter import croisé accidentel via règles d’architecture automatisées.
- Les DTO web ne traversent pas jusqu’au domaine.
- Les tests d’architecture deviennent un garde-fou d’équipe.

**Exemple réel (e-commerce)**
Un import direct de `JpaRepository` dans le domaine a été bloqué automatiquement par test d’architecture avant merge.

**Exemple code (implémentation)**
```java
@AnalyzeClasses(packages = "com.marketplace")
public class ArchitectureRulesTest {

	@Test
	void domainMustNotDependOnSpring() {
		noClasses().that().resideInAPackage("..domain..")
			.should().dependOnClassesThat().resideInAnyPackage("org.springframework..")
			.check(new ClassFileImporter().importPackages("com.marketplace"));
	}
}
```

**Erreurs fréquentes**
- Faire passer des annotations infra dans les objets métier.
- Ignorer les violations “petites” qui s’accumulent.

**Relance recruteur probable**
"Comment organiser les modules Maven/Gradle pour renforcer ces règles ?"

### P1A-Q48 - Refactoring guidé par tests et dette technique

**Question piège**
"Tu dois refactor un module risqué sans specs complètes. Par où commencer ?"

### Question simple (ou définition)

**Question**
"Refactoring guidé par tests et dette technique ?"

**Réponse courte**
"Je capture d'abord le comportement existant avec des characterization tests, puis je refactorise par petites étapes avec vérifications continues."

**Réponse senior**
"Strangler pattern sur zones à fort risque. Characterization tests pour figer l'existant, même imparfait. Refactoring incrémental : extraction, nommage, isolation side effects. Définir métriques de succès : defect rate, lead time, complexity. Communiquer la dette technique en termes business (risque incident, vitesse feature)."

---

**Réponse courte**
Je capture d’abord le comportement existant avec des characterization tests, puis je refactorise par petites étapes avec vérifications continues.

**Réponse senior**
- Strangler pattern sur zones à fort risque.
- Characterization tests pour figer l’existant, même imparfait.
- Refactoring incrémental: extraction, nommage, isolation side effects.
- Définir métriques de succès: defect rate, lead time, complexity.
- Communiquer la dette technique en termes business (risque incident, vitesse feature).

**Exemple réel (e-commerce)**
Moteur de promotions legacy de 2k lignes refactoré en 6 itérations, avec baisse des incidents de pricing et réduction du temps de livraison des nouvelles règles.

**Exemple code (implémentation)**
```java
class LegacyDiscountCharacterizationTest {

	@Test
	void shouldKeepCurrentBehaviorForVipCustomer() {
		LegacyDiscountEngine engine = new LegacyDiscountEngine();
		BigDecimal result = engine.compute("VIP", new BigDecimal("120"));
		assertThat(result).isEqualByComparingTo("96.00");
	}
}
```

**Erreurs fréquentes**
- Refactorisation massive sans filet de tests.
- Mélanger refactor et nouveaux comportements dans le même commit.

**Relance recruteur probable**
"Comment priorises-tu les zones de dette à traiter d’abord ?"

### P1A-Q49 - Ubiquitous Language: alignement dev-métier

**Question piège**
"C’est quoi concrètement l’Ubiquitous Language dans une équipe agile ?"

### Question simple (ou définition)

**Question**
"Ubiquitous Language : alignement dev-métier ?"

**Réponse courte**
"C'est un vocabulaire partagé, précis et vivant entre métier et technique, reflété dans le code, les API, les événements et les discussions."

**Réponse senior**
"Le langage n'est pas un glossaire figé : il évolue avec le produit. Noms de classes, endpoints, events doivent refléter les termes métier réels. Réduire les traductions ambiguës (ex : "availability" vs "stock"). Ateliers réguliers product-tech pour recalibrer le vocabulaire. Impact direct : moins de bugs de compréhension, onboarding plus rapide."

---

**Réponse courte**
C’est un vocabulaire partagé, précis et vivant entre métier et technique, reflété dans le code, les API, les événements et les discussions.

**Réponse senior**
- Le langage n’est pas un glossaire figé: il évolue avec le produit.
- Noms de classes, endpoints, events doivent refléter les termes métier réels.
- Réduire les traductions ambiguës (ex: “availability” vs “stock”).
- Ateliers réguliers product-tech pour recalibrer le vocabulaire.
- Impact direct: moins de bugs de compréhension, onboarding plus rapide.

**Exemple réel (e-commerce)**
Remplacement du terme interne “basket” par “cart” partout pour aligner front, back, analytics et support client.

**Exemple code (implémentation)**
```java
public record AddItemToCartCommand(String cartId, String sku, int quantity) {}
public record CartItemAddedEvent(String cartId, String sku, int quantity) {}

@RestController
@RequestMapping("/api/carts")
public class CartController {
	@PostMapping("/{cartId}/items")
	public ResponseEntity<Void> addItem(@PathVariable String cartId,
										@RequestBody AddItemRequest req) {
		// use AddItemToCartCommand
		return ResponseEntity.accepted().build();
	}
}
```

**Erreurs fréquentes**
- Garder des noms historiques opaques “legacy” sans clarification.
- Multiplier synonymes pour le même concept métier.

**Relance recruteur probable**
"Que fais-tu quand deux départements utilisent des termes différents ?"

### P1A-Q50 - Design review en entretien: évaluer une architecture candidate

**Question piège**
"Comment critiques-tu une architecture sans juste donner ton opinion ?"

### Question simple (ou définition)

**Question**
"Design review en entretien : évaluer une architecture candidate ?"

**Réponse courte**
"J'utilise une grille explicite : exigences fonctionnelles/non fonctionnelles, risques, trade-offs, coût opérationnel, et plan d'évolution. Je critique avec hypothèses testables, pas avec préférences."

**Réponse senior**
"Clarifier contraintes : charge, SLA, sécurité, budget équipe. Évaluer couplage, single points of failure, observabilité, déployabilité. Vérifier cohérence des transactions et modes de défaillance. Proposer alternatives avec impacts mesurables. Conclure par décision contextualisée et plan d'itération."

---

**Réponse courte**
J’utilise une grille explicite: exigences fonctionnelles/non fonctionnelles, risques, trade-offs, coût opérationnel, et plan d’évolution. Je critique avec hypothèses testables, pas avec préférences.

**Réponse senior**
- Clarifier contraintes: charge, SLA, sécurité, budget équipe.
- Évaluer couplage, single points of failure, observabilité, déployabilité.
- Vérifier cohérence des transactions et modes de défaillance.
- Proposer alternatives avec impacts mesurables.
- Conclure par décision contextualisée et plan d’itération.

**Exemple réel (e-commerce)**
Proposition initiale full sync entre 6 services. Recommandation: garder sync pour checkout critique et basculer post-traitement en asynchrone pour résilience.

**Exemple code (implémentation)**
```java
public record ArchitectureReviewResult(
	List<String> strengths,
	List<String> risks,
	List<String> recommendations
) {}

public class ArchitectureReviewer {
	public ArchitectureReviewResult review(SystemContext ctx) {
		List<String> strengths = List.of("Clear bounded contexts", "Idempotent payments");
		List<String> risks = List.of("Sync dependency chain too deep", "No replay strategy for events");
		List<String> recommendations = List.of("Introduce outbox", "Add circuit breakers and SLOs");
		return new ArchitectureReviewResult(strengths, risks, recommendations);
	}
}
```

**Erreurs fréquentes**
- Donner un verdict sans relier aux contraintes métier.
- Ignorer les coûts d’exploitation et la capacité réelle de l’équipe.

**Relance recruteur probable**
"Quel compromis fais-tu si l’équipe est petite et non experte Kafka ?"

---

## Pack P1-A - Lot 2/2 (10 questions)

### P1A-Q51 - Event storming rapide: cadrer un domaine en 90 minutes

**Question piège**
"Si tu as peu de temps, comment fais-tu un event storming utile et pas théorique ?"

### Question simple (ou définition)

**Question**
"Event storming rapide : cadrer un domaine en 90 minutes ?"

**Réponse courte**
"Je cible un seul flux métier critique, j'aligne métier-tech autour des événements passés, puis je dérive commandes, agrégats, politiques et points de douleur. L'objectif est de clarifier rapidement le modèle et les frontières."

**Réponse senior**
"Préparer scope précis et participants décisionnaires. Démarrer par événements métier au passé (OrderPlaced, PaymentFailed). Identifier commandes déclenchantes et règles. Repérer hot spots : ambiguïtés, délais, responsabilités floues. Sortie actionnable : backlog de décisions architecture + nomenclature ubiquitaire."

---

**Réponse courte**
Je cible un seul flux métier critique, j’aligne métier-tech autour des événements passés, puis je dérive commandes, agrégats, politiques et points de douleur. L’objectif est de clarifier rapidement le modèle et les frontières.

**Réponse senior**
- Préparer scope précis et participants décisionnaires.
- Démarrer par événements métier au passé (OrderPlaced, PaymentFailed).
- Identifier commandes déclenchantes et règles.
- Repérer hot spots: ambiguïtés, délais, responsabilités floues.
- Sortie actionnable: backlog de décisions architecture + nomenclature ubiquitaire.

**Exemple réel (e-commerce)**
Atelier express sur retours/remboursements: découverte d’un conflit entre logique logistique et politique commerciale, résolu par séparation de contexte.

**Exemple code (implémentation)**
```java
public sealed interface DomainEvent permits OrderPlaced, PaymentFailed, RefundApproved {}

public record OrderPlaced(String orderId, Instant occurredAt) implements DomainEvent {}
public record PaymentFailed(String orderId, String reason, Instant occurredAt) implements DomainEvent {}
public record RefundApproved(String orderId, Instant occurredAt) implements DomainEvent {}

public record EventStormingOutput(List<String> commands, List<DomainEvent> events, List<String> hotspots) {}
```

**Erreurs fréquentes**
- Atelier trop large couvrant 5 domaines à la fois.
- Absence d’acteurs métier dans l’atelier.

**Relance recruteur probable**
"Comment transformes-tu l’atelier en décisions techniques concrètes ?"

### P1A-Q52 - CQRS: quand c’est pertinent, quand c’est excessif

**Question piège**
"Pourquoi ne pas appliquer CQRS partout ?"

### Question simple (ou définition)

**Question**
"CQRS : quand c'est pertinent, quand c'est excessif ?"

**Réponse courte**
"CQRS apporte valeur quand lectures/écritures ont des besoins très différents. L'appliquer partout augmente complexité, duplication de modèles et coûts opérationnels."

**Réponse senior**
"Pertinent si read model riche, projections multiples, forte charge lecture. Peu utile pour domaine simple CRUD stable. Coûts : eventual consistency, outbox/projections, monitoring de lag. Décision locale par bounded context, pas doctrine globale. Évaluer ROI : performance, autonomie équipe, complexité de support."

---

**Réponse courte**
CQRS apporte valeur quand lectures/écritures ont des besoins très différents. L’appliquer partout augmente complexité, duplication de modèles et coûts opérationnels.

**Réponse senior**
- Pertinent si read model riche, projections multiples, forte charge lecture.
- Peu utile pour domaine simple CRUD stable.
- Coûts: eventual consistency, outbox/projections, monitoring de lag.
- Décision locale par bounded context, pas doctrine globale.
- Évaluer ROI: performance, autonomie équipe, complexité de support.

**Exemple réel (e-commerce)**
CQRS adopté sur recherche catalogue et analytics commandes, mais pas sur gestion simple des adresses client.

**Exemple code (implémentation)**
```java
public record CreateOrderCommand(String customerId, List<String> skus) {}
public record OrderSummaryView(String orderId, String status, BigDecimal total) {}

public interface OrderCommandService {
	String create(CreateOrderCommand command);
}

public interface OrderQueryService {
	OrderSummaryView findSummary(String orderId);
}
```

**Erreurs fréquentes**
- Introduire des bus/events pour un besoin inexistant.
- Oublier de traiter le lag de projection.

**Relance recruteur probable**
"Comment expliques-tu l’eventual consistency au product owner ?"

### P1A-Q53 - Anemic domain model vs rich domain model

**Question piège**
"Pourquoi le modèle anémique pose problème si ça marche ?"

### Question simple (ou définition)

**Question**
"Anemic domain model vs rich domain model ?"

**Réponse courte**
"Parce que les règles métier se dispersent dans les services/utilitaires, ce qui fragilise la cohérence et augmente le risque de régressions."

**Réponse senior**
"Modèle riche encapsule invariants et transitions valides. Modèle anémique favorise scripts transactionnels dispersés. Compromis : rester pragmatique pour domaines simples. Pour coeur métier évolutif, enrichir le domaine améliore testabilité et lisibilité. L'essentiel est de garder les invariants au plus près de la donnée métier."

---

**Réponse courte**
Parce que les règles métier se dispersent dans les services/utilitaires, ce qui fragilise la cohérence et augmente le risque de régressions.

**Réponse senior**
- Modèle riche encapsule invariants et transitions valides.
- Modèle anémique favorise scripts transactionnels dispersés.
- Compromis: rester pragmatique pour domaines simples.
- Pour coeur métier évolutif, enrichir le domaine améliore testabilité et lisibilité.
- L’essentiel est de garder les invariants au plus près de la donnée métier.

**Exemple réel (e-commerce)**
Règles de changement de statut commande dispersées dans 4 services. Consolidation dans l’agrégat `Order` a réduit les états incohérents.

**Exemple code (implémentation)**
```java
public class Order {
	private OrderStatus status;

	public void cancel(String reason) {
		if (status == OrderStatus.SHIPPED) {
			throw new IllegalStateException("Cannot cancel shipped order");
		}
		status = OrderStatus.CANCELLED;
	}

	public void markShipped() {
		if (status != OrderStatus.PAID) {
			throw new IllegalStateException("Only paid orders can be shipped");
		}
		status = OrderStatus.SHIPPED;
	}
}
```

**Erreurs fréquentes**
- Ajouter des méthodes domaine sans vraies règles.
- Laisser setters publics partout.

**Relance recruteur probable**
"Comment migrer progressivement depuis un modèle anémique ?"

### P1A-Q54 - Specification pattern pour règles métier combinables

**Question piège**
"Quand utilises-tu Specification au lieu de if/else ?"

### Question simple (ou définition)

**Question**
"Specification pattern pour règles métier combinables ?"

**Réponse courte**
"Je l'utilise quand les règles sont combinables, évolutives et doivent être testées indépendamment. Pour une règle simple et stable, un if/else clair suffit."

**Réponse senior**
"Avantage : composition (and, or, not) de règles réutilisables. Utile pour politiques commerciales modulaires. Permet de garder le code lisible malgré croissance des cas. Attention à ne pas transformer une logique simple en framework interne. Coupler à tests unitaires ciblés par spécification."

---

**Réponse courte**
Je l’utilise quand les règles sont combinables, évolutives et doivent être testées indépendamment. Pour une règle simple et stable, un if/else clair suffit.

**Réponse senior**
- Avantage: composition (`and`, `or`, `not`) de règles réutilisables.
- Utile pour politiques commerciales modulaires.
- Permet de garder le code lisible malgré croissance des cas.
- Attention à ne pas transformer une logique simple en framework interne.
- Coupler à tests unitaires ciblés par spécification.

**Exemple réel (e-commerce)**
Eligibilité promo dépendait de pays, segment client, canal et période. Specification a évité une cascade de conditions illisible.

**Exemple code (implémentation)**
```java
public interface Specification<T> {
	boolean isSatisfiedBy(T candidate);

	default Specification<T> and(Specification<T> other) {
		return c -> this.isSatisfiedBy(c) && other.isSatisfiedBy(c);
	}
}

public class VipCustomerSpec implements Specification<Customer> {
	public boolean isSatisfiedBy(Customer c) { return c.loyaltyLevel() >= 3; }
}

public class CountrySpec implements Specification<Customer> {
	public boolean isSatisfiedBy(Customer c) { return "FR".equals(c.country()); }
}
```

**Erreurs fréquentes**
- Sur-abstraction pour des règles triviales.
- Nommage de specs trop technique et non métier.

**Relance recruteur probable**
"Comment relier ce pattern à des requêtes SQL efficaces ?"

### P1A-Q55 - Domain service vs application service

**Question piège**
"Comment décides-tu qu’une logique va dans un domain service et pas un application service ?"

### Question simple (ou définition)

**Question**
"Domain service vs application service ?"

**Réponse courte**
"Le domain service contient une logique métier pure qui ne rentre pas naturellement dans un seul aggregate. L'application service orchestre use case, transactions et dépendances externes."

**Réponse senior**
"Domain service : logique métier conceptuelle, testable sans infra. Application service : coordination, ports externes, sécurité, transaction. Si la logique manipule API externes/side effects, elle est rarement pure domaine. Garder frontière claire réduit le couplage. Cette distinction améliore lisibilité et maintenance d'équipe."

---

**Réponse courte**
Le domain service contient une logique métier pure qui ne rentre pas naturellement dans un seul aggregate. L’application service orchestre use case, transactions et dépendances externes.

**Réponse senior**
- Domain service: logique métier conceptuelle, testable sans infra.
- Application service: coordination, ports externes, sécurité, transaction.
- Si la logique manipule API externes/side effects, elle est rarement pure domaine.
- Garder frontière claire réduit le couplage.
- Cette distinction améliore lisibilité et maintenance d’équipe.

**Exemple réel (e-commerce)**
Calcul d’allocation de remise multi-lignes (règle métier pure) dans domain service; application service orchestre persistance et publication d’événement.

**Exemple code (implémentation)**
```java
public class DiscountAllocationDomainService {
	public Map<String, BigDecimal> allocate(BigDecimal discount, List<OrderLine> lines) {
		BigDecimal total = lines.stream().map(OrderLine::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
		return lines.stream().collect(Collectors.toMap(
			OrderLine::sku,
			line -> discount.multiply(line.amount()).divide(total, 2, RoundingMode.HALF_UP)
		));
	}
}

@Service
public class ApplyDiscountUseCase {
	private final DiscountAllocationDomainService allocation;
	public ApplyDiscountUseCase(DiscountAllocationDomainService allocation) { this.allocation = allocation; }
}
```

**Erreurs fréquentes**
- Mettre toute logique dans services applicatifs “god class”.
- Injecter repositories dans des value objects.

**Relance recruteur probable**
"Donne un exemple d’erreur de frontière que tu as corrigée."

### P1A-Q56 - Anti-corruption layer face à un legacy

**Question piège**
"Pourquoi un ACL est parfois indispensable même s’il semble ‘du code en plus’ ?"

### Question simple (ou définition)

**Question**
"Anti-corruption layer face à un legacy ?"

**Réponse courte**
"Parce qu'il protège ton modèle domaine des concepts et anomalies legacy. Sans ACL, la dette externe contamine ton coeur métier."

**Réponse senior**
"ACL traduit formats, sémantiques et erreurs. Isole évolutions du système legacy. Permet de garder un langage métier propre en interne. Point central pour observabilité et résilience des appels legacy. Réduction de couplage long terme malgré coût initial."

---

**Réponse courte**
Parce qu’il protège ton modèle domaine des concepts et anomalies legacy. Sans ACL, la dette externe contamine ton coeur métier.

**Réponse senior**
- ACL traduit formats, sémantiques et erreurs.
- Isole évolutions du système legacy.
- Permet de garder un langage métier propre en interne.
- Point central pour observabilité et résilience des appels legacy.
- Réduction de couplage long terme malgré coût initial.

**Exemple réel (e-commerce)**
ERP legacy renvoyait des statuts ambigus pour expédition. ACL a normalisé vers un modèle `ShipmentStatus` cohérent.

**Exemple code (implémentation)**
```java
public enum ShipmentStatus { CREATED, IN_TRANSIT, DELIVERED, FAILED }

public class LegacyShipmentAcl {
	public ShipmentStatus mapStatus(String legacyCode) {
		return switch (legacyCode) {
			case "A" -> ShipmentStatus.CREATED;
			case "B" -> ShipmentStatus.IN_TRANSIT;
			case "C" -> ShipmentStatus.DELIVERED;
			default -> ShipmentStatus.FAILED;
		};
	}
}
```

**Erreurs fréquentes**
- Laisser des codes legacy fuiter dans le domaine.
- Mélanger traduction et logique métier dans le même composant.

**Relance recruteur probable**
"Comment testes-tu la compatibilité lors d’un changement API legacy ?"

### P1A-Q57 - Migration monolithe vers services: stratégie réaliste

**Question piège**
"Tu ferais un big bang pour passer en microservices ?"

### Question simple (ou définition)

**Question**
"Migration monolithe vers services : stratégie réaliste ?"

**Réponse courte**
"Non. Je préfère une migration incrémentale par domaine, en utilisant strangler pattern, observabilité renforcée et critères de sortie clairs."

**Réponse senior**
"Identifier d'abord les seams métier (ex : catalog, checkout). Extraire un service avec contrat stable et ownership clair. Mettre en place anti-corruption layer et eventing progressif. Mesurer impacts : latence, disponibilité, fréquence incident. Microservices ne sont pas un but; l'objectif est autonomie et scalabilité ciblée."

---

**Réponse courte**
Non. Je préfère une migration incrémentale par domaine, en utilisant strangler pattern, observabilité renforcée et critères de sortie clairs.

**Réponse senior**
- Identifier d’abord les seams métier (ex: catalog, checkout).
- Extraire un service avec contrat stable et ownership clair.
- Mettre en place anti-corruption layer et eventing progressif.
- Mesurer impacts: latence, disponibilité, fréquence incident.
- Microservices ne sont pas un but; l’objectif est autonomie et scalabilité ciblée.

**Exemple réel (e-commerce)**
Extraction progressive du module catalogue depuis monolithe, puis du pricing, avant de toucher checkout critique.

**Exemple code (implémentation)**
```java
@RestController
@RequestMapping("/internal/catalog-proxy")
public class CatalogStranglerController {
	private final LegacyCatalogService legacy;
	private final NewCatalogClient modern;

	@GetMapping("/{sku}")
	public CatalogView get(@PathVariable String sku,
						   @RequestParam(defaultValue = "false") boolean useNew) {
		return useNew ? modern.getBySku(sku) : legacy.getBySku(sku);
	}
}
```

**Erreurs fréquentes**
- Découper techniquement sans bounded context.
- Extraire trop tôt un service sans observabilité mature.

**Relance recruteur probable**
"Quels indicateurs te disent qu’un module est prêt à être extrait ?"

### P1A-Q58 - Alignement équipe et ownership domaine

**Question piège**
"Pourquoi l’architecture échoue parfois malgré un bon design technique ?"

### Question simple (ou définition)

**Question**
"Alignement équipe et ownership domaine ?"

**Réponse courte**
"Parce que l'ownership équipe ne suit pas les frontières métier. Sans responsabilité claire, les décisions deviennent lentes et le couplage organisationnel casse le design."

**Réponse senior**
"Team topology doit refléter les contexts critiques. Ownership explicite des services, SLOs et backlog. API contracts et cérémonies inter-équipe pour limiter dépendances. Garder interfaces minimales pour réduire coordination. Le design réussi est autant socio-technique que technique."

---

**Réponse courte**
Parce que l’ownership équipe ne suit pas les frontières métier. Sans responsabilité claire, les décisions deviennent lentes et le couplage organisationnel casse le design.

**Réponse senior**
- Team topology doit refléter les contexts critiques.
- Ownership explicite des services, SLOs et backlog.
- API contracts et cérémonies inter-équipe pour limiter dépendances.
- Garder interfaces minimales pour réduire coordination.
- Le design réussi est autant socio-technique que technique.

**Exemple réel (e-commerce)**
Fusion des responsabilités checkout/paiement dans une même squad a réduit drastiquement les incidents de handoff.

**Exemple code (implémentation)**
```java
public record ServiceOwnership(
	String serviceName,
	String owningTeam,
	String onCallRotation,
	String slo
) {}

public class OwnershipRegistry {
	private final Map<String, ServiceOwnership> ownershipByService = new HashMap<>();
	public void register(ServiceOwnership ownership) { ownershipByService.put(ownership.serviceName(), ownership); }
}
```

**Erreurs fréquentes**
- Ownership implicite et non documenté.
- Architecture découplée mais gouvernance centralisée lente.

**Relance recruteur probable**
"Comment gères-tu un domaine partagé par deux équipes ?"

### P1A-Q59 - Documentation architecture légère et utile

**Question piège**
"Comment documenter sans produire une doc morte en 2 semaines ?"

### Question simple (ou définition)

**Question**
"Documentation architecture légère et utile ?"

**Réponse courte**
"Je privilégie une documentation minimale vivante : ADRs, diagramme contexte/conteneurs, contrats API, et runbooks d'exploitation."

**Réponse senior**
"ADRs pour décisions structurantes et alternatives rejetées. C4 niveau 1/2 pour vision partagée. Contrats techniques versionnés (OpenAPI/events schema). Runbooks incidents et procédures de rollback. Revue doc intégrée au Definition of Done."

---

**Réponse courte**
Je privilégie une documentation minimale vivante: ADRs, diagramme contexte/conteneurs, contrats API, et runbooks d’exploitation.

**Réponse senior**
- ADRs pour décisions structurantes et alternatives rejetées.
- C4 niveau 1/2 pour vision partagée.
- Contrats techniques versionnés (OpenAPI/events schema).
- Runbooks incidents et procédures de rollback.
- Revue doc intégrée au Definition of Done.

**Exemple réel (e-commerce)**
ADRs sur choix outbox vs CDC ont évité de relancer le même débat à chaque incident d’intégration.

**Exemple code (implémentation)**
```java
public record Adr(
	String id,
	String title,
	String context,
	String decision,
	String consequences
) {}

public class AdrRepository {
	private final List<Adr> adrs = new ArrayList<>();
	public void add(Adr adr) { adrs.add(adr); }
}
```

**Erreurs fréquentes**
- Produire de gros documents non maintenus.
- Omettre le contexte et les compromis dans les décisions.

**Relance recruteur probable**
"Quels artefacts documentaires sont obligatoires selon toi ?"

### P1A-Q60 - Interview case: proposer et défendre les arbitrages

**Question piège**
"En design interview, comment éviter de donner une solution ‘générique’ ?"

### Question simple (ou définition)

**Question**
"Interview case : proposer et défendre les arbitrages ?"

**Réponse courte**
"Je commence par cadrer hypothèses et contraintes chiffrées, puis je propose une solution progressive avec risques et alternatives. Je défends mes choix par trade-offs mesurables."

**Réponse senior**
"Poser 5 questions clés : trafic, SLA, cohérence, sécurité, budget équipe. Construire une version V1 simple et évolutive. Identifier bottlenecks et plan d'amélioration V2/V3. Expliquer explicitement ce que je n'optimise pas immédiatement. Finir avec plan de validation : métriques, tests de charge, chaos drills."

---

**Réponse courte**
Je commence par cadrer hypothèses et contraintes chiffrées, puis je propose une solution progressive avec risques et alternatives. Je défends mes choix par trade-offs mesurables.

**Réponse senior**
- Poser 5 questions clés: trafic, SLA, cohérence, sécurité, budget équipe.
- Construire une version V1 simple et évolutive.
- Identifier bottlenecks et plan d’amélioration V2/V3.
- Expliquer explicitement ce que je n’optimise pas immédiatement.
- Finir avec plan de validation: métriques, tests de charge, chaos drills.

**Exemple réel (e-commerce)**
Sur un case "flash sale", proposition initiale synchrone simplifiée puis ajout progressif de queue, réservation stock et idempotence.

**Exemple code (implémentation)**
```java
public record DesignDecision(String topic, String choice, String rationale, String risk) {}

public class InterviewDesignTemplate {
	public List<DesignDecision> build() {
		return List.of(
			new DesignDecision("Consistency", "Local TX + outbox", "Avoid 2PC", "Eventual consistency"),
			new DesignDecision("Scalability", "Partition by sku", "Hot-key control", "Skew risk"),
			new DesignDecision("Security", "JWT + audience checks", "Zero trust", "Token revocation latency")
		);
	}
}
```

**Erreurs fréquentes**
- Sauter directement sur la stack sans cadrage besoins.
- Refuser de parler des limites de sa propre solution.

**Relance recruteur probable**
"Quel compromis changerais-tu en premier si le trafic double demain ?"

---

## Pack P1-B - Lot 1/2 (10 questions)

### P1B-Q61 - Reactor fundamentals: Publisher, Subscriber, backpressure

**Question piège**
"Explique Reactor sans réciter la théorie: qu’est-ce qui change concrètement en prod ?"

### Question simple (ou définition)

**Question**
"Reactor fundamentals : Publisher, Subscriber, backpressure ?"

**Réponse courte**
"Reactor formalise un flux non bloquant avec demande explicite (request(n)) via backpressure. En prod, cela permet de mieux contrôler la pression entre producteurs et consommateurs."

**Réponse senior**
"Publisher émet, Subscriber consomme, Subscription pilote la demande. Backpressure évite que le producteur inonde un consommateur lent. Le modèle est pull-driven côté demande, pas push naïf. En pratique : éviter OOM, lisser latence, mieux absorber pics I/O. Exige discipline sur opérateurs et points de blocage."

---

**Réponse courte**
Reactor formalise un flux non bloquant avec demande explicite (`request(n)`) via backpressure. En prod, cela permet de mieux contrôler la pression entre producteurs et consommateurs.

**Réponse senior**
- `Publisher` émet, `Subscriber` consomme, `Subscription` pilote la demande.
- Backpressure évite que le producteur inonde un consommateur lent.
- Le modèle est pull-driven côté demande, pas push naïf.
- En pratique: éviter OOM, lisser latence, mieux absorber pics I/O.
- Exige discipline sur opérateurs et points de blocage.

**Exemple réel (e-commerce)**
Flux de notifications commande: sans backpressure, pics marketing surchargeaient le service email; avec stratégie de demande et buffering borné, stabilité retrouvée.

**Exemple code (implémentation)**
```java
Flux<Integer> source = Flux.range(1, 1_000_000)
	.onBackpressureBuffer(10_000);

source
	.limitRate(500)
	.map(i -> i * 2)
	.subscribe(
		next -> {},
		error -> {},
		() -> {}
	);
```

**Erreurs fréquentes**
- Croire que réactif = plus rapide dans tous les cas.
- Ignorer la pression aval et buffer infini.

**Relance recruteur probable**
"Comment détectes-tu un problème de backpressure en production ?"

### P1B-Q62 - Opérateurs avancés: flatMap, concatMap, switchIfEmpty

**Question piège**
"Pourquoi `flatMap` peut casser l’ordre métier ?"

### Question simple (ou définition)

**Question**
"Opérateurs avancés : flatMap, concatMap, switchIfEmpty ?"

**Réponse courte**
"flatMap fusionne de façon concurrente et peut réordonner les résultats. Pour préserver l'ordre, on préfère concatMap ou flatMapSequential selon besoin."

**Réponse senior**
"flatMap : parallelisme, ordre non garanti. concatMap : ordre garanti, throughput souvent inférieur. switchIfEmpty : fallback élégant si source vide. Choix guidé par contrainte métier : ordering vs latence. Toujours documenter l'intention de l'opérateur pour l'équipe."

---

**Réponse courte**
`flatMap` fusionne de façon concurrente et peut réordonner les résultats. Pour préserver l’ordre, on préfère `concatMap` ou `flatMapSequential` selon besoin.

**Réponse senior**
- `flatMap`: parallelisme, ordre non garanti.
- `concatMap`: ordre garanti, throughput souvent inférieur.
- `switchIfEmpty`: fallback élégant si source vide.
- Choix guidé par contrainte métier: ordering vs latence.
- Toujours documenter l’intention de l’opérateur pour l’équipe.

**Exemple réel (e-commerce)**
Traitement des événements de statut colis: ordre obligatoire, passage de `flatMap` à `concatMap` pour éviter régressions de timeline.

**Exemple code (implémentation)**
```java
Flux<String> skuFlux = Flux.just("SKU-1", "SKU-2", "SKU-3");

Flux<PriceView> ordered = skuFlux
	.concatMap(this::fetchPriceReactive)
	.switchIfEmpty(Mono.just(new PriceView("N/A", BigDecimal.ZERO)));

private Mono<PriceView> fetchPriceReactive(String sku) {
	return Mono.just(new PriceView(sku, new BigDecimal("99.90")));
}
```

**Erreurs fréquentes**
- Utiliser `flatMap` par habitude sans besoin de concurrence.
- Cacher des erreurs via `switchIfEmpty` mal placé.

**Relance recruteur probable**
"Quand utiliser `flatMapSequential` plutôt que `concatMap` ?"

### P1B-Q63 - Gestion d’erreurs réactive: retry, fallback, contexte

**Question piège**
"Pourquoi `onErrorResume` peut masquer un bug grave ?"

### Question simple (ou définition)

**Question**
"Gestion d'erreurs réactive : retry, fallback, contexte ?"

**Réponse courte**
"Parce qu'il peut transformer silencieusement des erreurs critiques en fallback, rendant le problème invisible. Il faut cibler les exceptions et tracer explicitement."

**Réponse senior**
"Différencier erreurs transitoires vs fonctionnelles. retryWhen avec backoff+jitter pour transitoire. onErrorResume uniquement pour cas explicitement dégradables. Propager contexte de corrélation via Context Reactor. Toujours exposer métriques d'erreurs et taux fallback."

---

**Réponse courte**
Parce qu’il peut transformer silencieusement des erreurs critiques en fallback, rendant le problème invisible. Il faut cibler les exceptions et tracer explicitement.

**Réponse senior**
- Différencier erreurs transitoires vs fonctionnelles.
- `retryWhen` avec backoff+jitter pour transitoire.
- `onErrorResume` uniquement pour cas explicitement dégradables.
- Propager contexte de corrélation via `Context` Reactor.
- Toujours exposer métriques d’erreurs et taux fallback.

**Exemple réel (e-commerce)**
Fallback promo appliqué à tort sur erreur de validation métier: pertes de marge. Correction par filtrage strict des exceptions retriables.

**Exemple code (implémentation)**
```java
Mono<BigDecimal> discount = fetchDiscount()
	.retryWhen(Retry.backoff(3, Duration.ofMillis(200))
		.filter(ex -> ex instanceof TimeoutException))
	.onErrorResume(TimeoutException.class, ex -> Mono.just(BigDecimal.ZERO))
	.contextWrite(ctx -> ctx.put("traceId", UUID.randomUUID().toString()));
```

**Erreurs fréquentes**
- Fallback global qui cache les exceptions métier.
- Retry sur erreurs 4xx non retriables.

**Relance recruteur probable**
"Comment observes-tu la fréquence réelle des fallbacks ?"

### P1B-Q64 - Transactions réactives avec R2DBC: limites et patterns

**Question piège**
"`@Transactional` marche pareil en JDBC et R2DBC ?"

### Question simple (ou définition)

**Question**
"Transactions réactives avec R2DBC : limites et patterns ?"

**Réponse courte**
"Non. Le modèle est réactif et non bloquant, la transaction doit rester dans le flux Reactor. Les paradigmes JPA classiques ne se transposent pas 1:1."

**Réponse senior**
"R2DBC évite blocage I/O mais impose discipline de composition. Transactions pilotées via TransactionalOperator ou support réactif Spring. Pas de lazy loading JPA classique. Attention à ne pas faire du block() dans une transaction réactive. Cohérence distribuée reste un sujet séparé (outbox/saga)."

---

**Réponse courte**
Non. Le modèle est réactif et non bloquant, la transaction doit rester dans le flux Reactor. Les paradigmes JPA classiques ne se transposent pas 1:1.

**Réponse senior**
- R2DBC évite blocage I/O mais impose discipline de composition.
- Transactions pilotées via `TransactionalOperator` ou support réactif Spring.
- Pas de lazy loading JPA classique.
- Attention à ne pas faire du `block()` dans une transaction réactive.
- Cohérence distribuée reste un sujet séparé (outbox/saga).

**Exemple réel (e-commerce)**
Mise à jour réactive stock + commande sur PostgreSQL R2DBC: transaction locale réussie, puis outbox pour propagation événementielle.

**Exemple code (implémentation)**
```java
@Service
public class ReactiveOrderService {
	private final TransactionalOperator tx;
	private final ReactiveOrderRepository orders;
	private final ReactiveStockRepository stock;

	public ReactiveOrderService(TransactionalOperator tx,
								ReactiveOrderRepository orders,
								ReactiveStockRepository stock) {
		this.tx = tx;
		this.orders = orders;
		this.stock = stock;
	}

	public Mono<Void> placeOrder(String sku, int qty) {
		return stock.reserve(sku, qty)
			.then(orders.save(new ReactiveOrder(UUID.randomUUID().toString(), sku, qty)))
			.as(tx::transactional)
			.then();
	}
}
```

**Erreurs fréquentes**
- Mélanger calls bloquants JDBC dans pipeline réactif.
- Oublier la gestion d’erreur dans la chaîne transactionnelle.

**Relance recruteur probable**
"Comment fais-tu un rollback partiel dans ce contexte ?"

### P1B-Q65 - Tests réactifs avec StepVerifier

**Question piège**
"Pourquoi `block()` dans les tests réactifs est souvent une mauvaise idée ?"

### Question simple (ou définition)

**Question**
"Tests réactifs avec StepVerifier ?"

**Réponse courte**
"block() casse le modèle réactif et masque le comportement séquentiel/tempo du flux. StepVerifier teste explicitement les signaux onNext/onError/onComplete."

**Réponse senior**
"Valider ordre des événements et terminaison. Tester erreurs attendues sans exceptions masquées. Couvrir branches vides, fallback, retries. Test lisible aligné sur contrat Reactor. Permet de détecter regressions de chaîne d'opérateurs."

---

**Réponse courte**
`block()` casse le modèle réactif et masque le comportement séquentiel/tempo du flux. `StepVerifier` teste explicitement les signaux `onNext/onError/onComplete`.

**Réponse senior**
- Valider ordre des événements et terminaison.
- Tester erreurs attendues sans exceptions masquées.
- Couvrir branches vides, fallback, retries.
- Test lisible aligné sur contrat Reactor.
- Permet de détecter regressions de chaîne d’opérateurs.

**Exemple réel (e-commerce)**
Un flux de remises renvoyait un `onComplete` prématuré: StepVerifier a révélé la perte silencieuse d’éléments.

**Exemple code (implémentation)**
```java
@Test
void shouldReturnDiscountedPrice() {
	Mono<BigDecimal> result = Mono.just(new BigDecimal("100"))
		.map(p -> p.multiply(new BigDecimal("0.90")));

	StepVerifier.create(result)
		.expectNext(new BigDecimal("90.00"))
		.verifyComplete();
}
```

**Erreurs fréquentes**
- Assertions partielles sans vérifier la fin du flux.
- Utiliser `block()` partout dans les tests.

**Relance recruteur probable**
"Comment testes-tu un flux infini de manière déterministe ?"

### P1B-Q66 - Temps virtuel dans les tests Reactor

**Question piège**
"Comment testes-tu un retry avec backoff 30 secondes sans ralentir ta CI ?"

### Question simple (ou définition)

**Question**
"Temps virtuel dans les tests Reactor ?"

**Réponse courte**
"Avec temps virtuel (VirtualTimeScheduler) et StepVerifier.withVirtualTime, on simule l'écoulement du temps sans attendre réellement."

**Réponse senior**
"Tests rapides et déterministes sur logique temporelle. Permet de valider retries/backoff/timeout de façon fiable. Évite flaky tests liés au temps réel. Nécessite construction lazy du flux dans withVirtualTime. Bonne pratique pour pipelines critiques (paiement, notifications)."

---

**Réponse courte**
Avec temps virtuel (`VirtualTimeScheduler`) et `StepVerifier.withVirtualTime`, on simule l’écoulement du temps sans attendre réellement.

**Réponse senior**
- Tests rapides et déterministes sur logique temporelle.
- Permet de valider retries/backoff/timeout de façon fiable.
- Évite flaky tests liés au temps réel.
- Nécessite construction lazy du flux dans `withVirtualTime`.
- Bonne pratique pour pipelines critiques (paiement, notifications).

**Exemple réel (e-commerce)**
Retry anti-fraude avec backoff exponentiel testé en millisecondes de CI au lieu de minutes.

**Exemple code (implémentation)**
```java
@Test
void shouldRetryWithBackoffUsingVirtualTime() {
	StepVerifier.withVirtualTime(() -> Mono.error(new TimeoutException())
			.retryWhen(Retry.backoff(2, Duration.ofSeconds(10))))
		.thenAwait(Duration.ofSeconds(25))
		.expectError(TimeoutException.class)
		.verify();
}
```

**Erreurs fréquentes**
- Construire le flux avant activation du temps virtuel.
- Confondre temps logique et temps mur système.

**Relance recruteur probable**
"Comment tests-tu un timeout global combiné à plusieurs retries ?"

### P1B-Q67 - JUnit 5 avancé: paramétrés, nested, extensions

**Question piège**
"Tu utilises quoi de JUnit 5 au-delà du test basique ?"

### Question simple (ou définition)

**Question**
"JUnit 5 avancé : paramétrés, nested, extensions ?"

**Réponse courte**
"Tests paramétrés pour couverture de cas, @Nested pour structurer scénarios, et extensions pour réutiliser setup/teardown cross-tests."

**Réponse senior**
"Paramétrés réduisent duplication et augmentent lisibilité. @Nested modélise contexte métier (commande payée, annulée, etc.). Extensions personnalisées standardisent fixtures et assertions transverses. Combiner avec tags pour stratégie CI ciblée. Objectif : tests expressifs et maintenables."

---

**Réponse courte**
Tests paramétrés pour couverture de cas, `@Nested` pour structurer scénarios, et extensions pour réutiliser setup/teardown cross-tests.

**Réponse senior**
- Paramétrés réduisent duplication et augmentent lisibilité.
- `@Nested` modélise contexte métier (commande payée, annulée, etc.).
- Extensions personnalisées standardisent fixtures et assertions transverses.
- Combiner avec tags pour stratégie CI ciblée.
- Objectif: tests expressifs et maintenables.

**Exemple réel (e-commerce)**
Règles de shipping testées sur 20 pays via tests paramétrés au lieu de 20 méthodes quasi identiques.

**Exemple code (implémentation)**
```java
@Nested
class ShippingFeeTests {

	@ParameterizedTest
	@CsvSource({"FR,5.99", "DE,6.99", "ES,7.99"})
	void shouldComputeCountryShipping(String country, BigDecimal expected) {
		BigDecimal fee = ShippingPolicy.feeFor(country);
		assertThat(fee).isEqualByComparingTo(expected);
	}
}
```

**Erreurs fréquentes**
- Paramétrés illisibles avec trop de colonnes.
- Setup global lourd partagé inutilement.

**Relance recruteur probable**
"Comment organises-tu tags et suites pour feedback rapide ?"

### P1B-Q68 - Mockito avancé: spies, captors, strict stubbing

**Question piège**
"Quand un spy est utile et quand il devient un smell ?"

### Question simple (ou définition)

**Question**
"Mockito avancé : spies, captors, strict stubbing ?"

**Réponse courte**
"Un spy est utile pour observer partiellement un vrai objet si nécessaire. Mais s'il devient central, cela révèle souvent une conception trop couplée ou difficile à isoler."

**Réponse senior**
"ArgumentCaptor pour valider payload exact envoyé à un port. Strict stubbing détecte stubs inutiles et tests mensongers. Préférer mocks simples et assertions comportementales. Spies réservés à cas limités (legacy, wrappers). Test doit rester clair sur intention métier."

---

**Réponse courte**
Un spy est utile pour observer partiellement un vrai objet si nécessaire. Mais s’il devient central, cela révèle souvent une conception trop couplée ou difficile à isoler.

**Réponse senior**
- `ArgumentCaptor` pour valider payload exact envoyé à un port.
- Strict stubbing détecte stubs inutiles et tests mensongers.
- Préférer mocks simples et assertions comportementales.
- Spies réservés à cas limités (legacy, wrappers).
- Test doit rester clair sur intention métier.

**Exemple réel (e-commerce)**
Validation d’un événement `OrderPlaced` publié avec mauvais montant détectée via captor sur bus interne mocké.

**Exemple code (implémentation)**
```java
@Test
void shouldPublishOrderPlacedEvent() {
	EventBus bus = mock(EventBus.class);
	OrderService service = new OrderService(bus);

	service.place("order-1", new BigDecimal("120"));

	ArgumentCaptor<OrderPlacedEvent> captor = ArgumentCaptor.forClass(OrderPlacedEvent.class);
	verify(bus).publish(captor.capture());
	assertThat(captor.getValue().orderId()).isEqualTo("order-1");
}
```

**Erreurs fréquentes**
- Tester des interactions inutiles au lieu du résultat métier.
- Stubbing trop large qui masque un bug.

**Relance recruteur probable**
"Comment évites-tu les tests fragiles après refactor interne ?"

### P1B-Q69 - Robot Framework: place dans une stratégie d’intégration

**Question piège**
"Robot Framework remplace-t-il tes tests backend ?"

### Question simple (ou définition)

**Question**
"Robot Framework : place dans une stratégie d'intégration ?"

**Réponse courte**
"Non. Robot Framework complète la stratégie pour des scénarios E2E lisibles par QA/PO. Il ne remplace pas les tests unitaires/intégration techniques."

**Réponse senior**
"Atout : DSL lisible, collaboration QA-tech. Bon pour parcours critiques cross-systèmes. Plus lent et fragile que tests unitaires/intégration ciblés. À réserver à un petit set de parcours business clés. Coupler avec données de test maîtrisées et environnements stables."

---

**Réponse courte**
Non. Robot Framework complète la stratégie pour des scénarios E2E lisibles par QA/PO. Il ne remplace pas les tests unitaires/intégration techniques.

**Réponse senior**
- Atout: DSL lisible, collaboration QA-tech.
- Bon pour parcours critiques cross-systèmes.
- Plus lent et fragile que tests unitaires/intégration ciblés.
- À réserver à un petit set de parcours business clés.
- Coupler avec données de test maîtrisées et environnements stables.

**Exemple réel (e-commerce)**
Parcours E2E "ajout panier -> paiement -> confirmation" automatisé Robot a détecté une régression front-back non couverte par tests API isolés.

**Exemple code (implémentation)**
```robot
*** Test Cases ***
Checkout Happy Path
	Create Session    api    https://api.marketplace.test
	${resp}=    POST On Session    api    /api/orders    json={"customerId":"c1","items":["SKU-1"]}
	Should Be Equal As Integers    ${resp.status_code}    202
```

**Erreurs fréquentes**
- Trop de scénarios Robot détaillés bas niveau.
- Environnements non maîtrisés causant flaky tests.

**Relance recruteur probable**
"Quels scénarios E2E gardes-tu absolument dans Robot ?"

### P1B-Q70 - Gatling: tests de performance orientés SLA

**Question piège**
"Comment éviter un test de charge ‘spectacle’ sans valeur ?"

### Question simple (ou définition)

**Question**
"Gatling : tests de performance orientés SLA ?"

**Réponse courte**
"Je définis d'abord objectifs SLO/SLA, profils de trafic réalistes et seuils de réussite. Le test doit répondre à une question d'architecture précise."

**Réponse senior**
"Profils : baseline, stress, spike, soak. Mesurer p95/p99, error rate, saturation ressources. Corréler résultats applicatifs et infra (CPU, GC, DB waits). Intégrer gates automatiques dans CI/CD pour endpoints critiques. Capitaliser avec un rapport actionnable, pas juste des graphes."

---

**Réponse courte**
Je définis d’abord objectifs SLO/SLA, profils de trafic réalistes et seuils de réussite. Le test doit répondre à une question d’architecture précise.

**Réponse senior**
- Profils: baseline, stress, spike, soak.
- Mesurer p95/p99, error rate, saturation ressources.
- Corréler résultats applicatifs et infra (CPU, GC, DB waits).
- Intégrer gates automatiques dans CI/CD pour endpoints critiques.
- Capitaliser avec un rapport actionnable, pas juste des graphes.

**Exemple réel (e-commerce)**
Test spike Black Friday a montré que checkout tenait, mais payment callback saturait thread pool; correction avant lancement.

**Exemple code (implémentation)**
```scala
class CheckoutSimulation extends Simulation {
  val httpProtocol = http.baseUrl("https://api.marketplace.test")

  val scn = scenario("Checkout Flow")
	.exec(http("create-order")
	  .post("/api/orders")
	  .body(StringBody("{""customerId"":""c1"",""items"": [""SKU-1""]}"))
	  .asJson
	  .check(status.is(202)))

  setUp(
	scn.inject(rampUsers(500).during(60))
  ).protocols(httpProtocol)
}
```

**Erreurs fréquentes**
- Ignorer dataset réaliste et contention DB.
- Conclure uniquement sur moyenne au lieu de p99.

**Relance recruteur probable**
"Quel plan d’action tu proposes si p99 dépasse le SLO de 2x ?"

---

## Pack P1-B - Lot 2/2 (10 questions)

### P1B-Q71 - Debug WebFlux: modèle de threads et blocages cachés

**Question piège**
"Comment prouves-tu qu’un endpoint WebFlux bloque en silence ?"

### Question simple (ou définition)

**Question**
"Debug WebFlux : modèle de threads et blocages cachés ?"

**Réponse courte**
"Je corrèle thread dumps, traces Reactor et latence p95/p99, puis j'utilise BlockHound en environnement de test pour détecter les appels bloquants dans les pipelines."

**Réponse senior**
"WebFlux repose sur event-loop, donc blocage = impact global. Vérifier usage de block(), JDBC classique, I/O fichier synchrone. Isoler tâches bloquantes avec scheduler dédié si inévitable. Mesurer queueing et starvation des threads Netty. Ajouter garde-fous de détection en CI."

---

**Réponse courte**
Je corrèle thread dumps, traces Reactor et latence p95/p99, puis j’utilise BlockHound en environnement de test pour détecter les appels bloquants dans les pipelines.

**Réponse senior**
- WebFlux repose sur event-loop, donc blocage = impact global.
- Vérifier usage de `block()`, JDBC classique, I/O fichier synchrone.
- Isoler tâches bloquantes avec scheduler dédié si inévitable.
- Mesurer queueing et starvation des threads Netty.
- Ajouter garde-fous de détection en CI.

**Exemple réel (e-commerce)**
Un appel JDBC legacy dans un pipeline réactif bloquait les threads event-loop pendant les pics de commandes.

**Exemple code (implémentation)**
```java
Mono<OrderView> flow = repository.findReactive(orderId)
	.publishOn(Schedulers.boundedElastic()) // isolation temporaire d'une tâche bloquante
	.map(order -> enrichBlocking(order));

private OrderView enrichBlocking(Order order) {
	return new OrderView(order.id(), "ENRICHED");
}
```

**Erreurs fréquentes**
- Ignorer les warnings de blocage car “ça marche en local”.
- Mettre tout sur boundedElastic sans limite de coût.

**Relance recruteur probable**
"Quels signaux t’alertent d’une starvation d’event-loop ?"

### P1B-Q72 - Propagation de contexte en réactif: MDC et traceId

**Question piège**
"Pourquoi ton traceId disparaît en WebFlux ?"

### Question simple (ou définition)

**Question**
"Propagation de contexte en réactif : MDC et traceId ?"

**Réponse courte**
"Parce que le contexte thread-local classique (MDC) ne suit pas automatiquement les changements de threads réactifs. Il faut propager via Reactor Context."

**Réponse senior**
"ThreadLocal n'est pas fiable en modèle réactif. Utiliser contextWrite et extraction au bon endroit. Coupler avec librairies d'observabilité compatibles Reactor. S'assurer que logs incluent traceId/correlationId sur tous les hops. Tester explicitement la propagation en intégration."

---

**Réponse courte**
Parce que le contexte thread-local classique (MDC) ne suit pas automatiquement les changements de threads réactifs. Il faut propager via Reactor Context.

**Réponse senior**
- ThreadLocal n’est pas fiable en modèle réactif.
- Utiliser `contextWrite` et extraction au bon endroit.
- Coupler avec librairies d’observabilité compatibles Reactor.
- S’assurer que logs incluent traceId/correlationId sur tous les hops.
- Tester explicitement la propagation en intégration.

**Exemple réel (e-commerce)**
Perte de corrélation entre API checkout et appel anti-fraude: impossible de diagnostiquer incident avant correction du contexte.

**Exemple code (implémentation)**
```java
Mono<String> pipeline = Mono.deferContextual(ctx -> {
		String traceId = ctx.getOrDefault("traceId", "missing");
		return Mono.just("trace=" + traceId);
	})
	.contextWrite(Context.of("traceId", UUID.randomUUID().toString()));
```

**Erreurs fréquentes**
- Utiliser uniquement MDC en WebFlux.
- Écraser le contexte plutôt que l’enrichir.

**Relance recruteur probable**
"Comment standardises-tu cette propagation dans toute l’équipe ?"

### P1B-Q73 - WebFlux Security avec OAuth2 JWT

**Question piège**
"La config sécurité WebFlux est identique à MVC ?"

### Question simple (ou définition)

**Question**
"WebFlux Security avec OAuth2 JWT ?"

**Réponse courte**
"Le principe est similaire, mais la stack est différente : SecurityWebFilterChain et composants réactifs (ReactiveJwtDecoder, etc.)."

**Réponse senior**
"Utiliser la chaîne de web filters réactive. Validation JWT identique en exigences sécurité (iss, aud, scopes). Autorisation endpoint et method-level possible en réactif. Attention aux adaptateurs bloquants côté authz personnalisée. Tester les chemins 401/403 avec WebTestClient."

---

**Réponse courte**
Le principe est similaire, mais la stack est différente: `SecurityWebFilterChain` et composants réactifs (`ReactiveJwtDecoder`, etc.).

**Réponse senior**
- Utiliser la chaîne de web filters réactive.
- Validation JWT identique en exigences sécurité (`iss`, `aud`, scopes).
- Autorisation endpoint et method-level possible en réactif.
- Attention aux adaptateurs bloquants côté authz personnalisée.
- Tester les chemins 401/403 avec WebTestClient.

**Exemple réel (e-commerce)**
API de suivi colis en WebFlux: authentification JWT et autorisation sur scope `shipment:read` pour éviter exposition cross-tenant.

**Exemple code (implémentation)**
```java
@Bean
SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
	return http
		.csrf(ServerHttpSecurity.CsrfSpec::disable)
		.authorizeExchange(ex -> ex
			.pathMatchers("/actuator/health").permitAll()
			.pathMatchers("/api/shipments/**").hasAuthority("SCOPE_shipment:read")
			.anyExchange().authenticated())
		.oauth2ResourceServer(ServerHttpSecurity.OAuth2ResourceServerSpec::jwt)
		.build();
}
```

**Erreurs fréquentes**
- Réutiliser des composants MVC non réactifs.
- Oublier les tests de chemins interdits.

**Relance recruteur probable**
"Comment injectes-tu une règle d’autorisation tenant-aware en réactif ?"

### P1B-Q74 - Tuning WebClient: pool connexions, timeout, retry

**Question piège**
"Pourquoi un timeout global seul n’est pas suffisant ?"

### Question simple (ou définition)

**Question**
"Tuning WebClient : pool connexions, timeout, retry ?"

**Réponse courte**
"Parce qu'il faut borner chaque étape : connexion, réponse, read/write, plus la stratégie de retry conditionnelle. Sinon, la latence peut exploser sous contention."

**Réponse senior**
"Régler pool de connexions selon charge réelle. Timeouts distincts : connect, response, read, write. Retry borné sur erreurs transitoires uniquement. Surveiller saturation du pool et pending acquires. Adapter tuning par dépendance externe (PSP, fraude, shipping)."

---

**Réponse courte**
Parce qu’il faut borner chaque étape: connexion, réponse, read/write, plus la stratégie de retry conditionnelle. Sinon, la latence peut exploser sous contention.

**Réponse senior**
- Régler pool de connexions selon charge réelle.
- Timeouts distincts: connect, response, read, write.
- Retry borné sur erreurs transitoires uniquement.
- Surveiller saturation du pool et pending acquires.
- Adapter tuning par dépendance externe (PSP, fraude, shipping).

**Exemple réel (e-commerce)**
Sous pic promo, pool trop petit vers PSP: files d’attente et timeouts en cascade, corrigés par tuning et circuit breaker.

**Exemple code (implémentation)**
```java
ConnectionProvider provider = ConnectionProvider.builder("psp-pool")
	.maxConnections(200)
	.pendingAcquireMaxCount(500)
	.build();

HttpClient httpClient = HttpClient.create(provider)
	.responseTimeout(Duration.ofSeconds(2));

WebClient client = WebClient.builder()
	.clientConnector(new ReactorClientHttpConnector(httpClient))
	.build();
```

**Erreurs fréquentes**
- Retry aveugle qui surcharge la dépendance.
- Tuning copié-collé sans métriques.

**Relance recruteur probable**
"Quels dashboards minimum pour piloter ce client ?"

### P1B-Q75 - Contract testing API: consumer-driven contracts

**Question piège**
"Pourquoi des tests d’intégration complets ne remplacent pas les contrats ?"

### Question simple (ou définition)

**Question**
"Contract testing API : consumer-driven contracts ?"

**Réponse courte**
"Les contrats valident explicitement l'interface provider-consumer et détectent tôt les changements incompatibles. Les intégrations lourdes arrivent souvent trop tard."

**Réponse senior**
"CDC sécurise évolution des APIs inter-équipes. Permet de versionner attentes minimales des consumers. Réduit dépendance à un environnement intégré fragile. Complète, ne remplace pas, les tests end-to-end. Idéal pour front Angular et back Spring découplés."

---

**Réponse courte**
Les contrats valident explicitement l’interface provider-consumer et détectent tôt les changements incompatibles. Les intégrations lourdes arrivent souvent trop tard.

**Réponse senior**
- CDC sécurise évolution des APIs inter-équipes.
- Permet de versionner attentes minimales des consumers.
- Réduit dépendance à un environnement intégré fragile.
- Complète, ne remplace pas, les tests end-to-end.
- Idéal pour front Angular et back Spring découplés.

**Exemple réel (e-commerce)**
Un renommage de champ JSON commande a cassé le front en staging; un contrat consumer aurait bloqué la régression au build provider.

**Exemple code (implémentation)**
```java
// Extrait conceptuel de test contrat provider
class OrderContractProviderTest {
	@Test
	void shouldExposeOrderWithExpectedSchema() {
		String payload = "{\"orderId\":\"o-1\",\"status\":\"PAID\"}";
		assertThat(payload).contains("orderId").contains("status");
	}
}
```

**Erreurs fréquentes**
- Contrats trop permissifs et peu utiles.
- Ignorer la gouvernance version des contrats.

**Relance recruteur probable**
"Comment intègres-tu CDC dans pipeline CI/CD ?"

### P1B-Q76 - Tests Kafka: embedded vs Testcontainers

**Question piège**
"Quand utiliser Embedded Kafka et quand Testcontainers Kafka ?"

### Question simple (ou définition)

**Question**
"Tests Kafka : embedded vs Testcontainers ?"

**Réponse courte**
"Embedded est rapide pour tests ciblés, mais Testcontainers est plus fidèle à la prod. Pour bugs d'intégration réels, Testcontainers est généralement plus fiable."

**Réponse senior**
"Embedded : feedback rapide, mais parfois écart comportemental. Testcontainers : environnement proche prod, meilleur pour sérialisation/offsets/config. Stratégie mixte : embedded pour unit/integration light, containers pour suites critiques. Fixer versions broker pour reproductibilité. Monitorer durée tests pour garder CI soutenable."

---

**Réponse courte**
Embedded est rapide pour tests ciblés, mais Testcontainers est plus fidèle à la prod. Pour bugs d’intégration réels, Testcontainers est généralement plus fiable.

**Réponse senior**
- Embedded: feedback rapide, mais parfois écart comportemental.
- Testcontainers: environnement proche prod, meilleur pour sérialisation/offsets/config.
- Stratégie mixte: embedded pour unit/integration light, containers pour suites critiques.
- Fixer versions broker pour reproductibilité.
- Monitorer durée tests pour garder CI soutenable.

**Exemple réel (e-commerce)**
Un problème de partition assignment n’apparaissait pas en embedded, seulement en environnement Kafka réel via container.

**Exemple code (implémentation)**
```java
@Testcontainers
class KafkaIntegrationTest {
	@Container
	static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:7.6.1"));

	@Test
	void shouldPublishOrderEvent() {
		String bootstrap = kafka.getBootstrapServers();
		assertThat(bootstrap).isNotBlank();
	}
}
```

**Erreurs fréquentes**
- Mélanger trop de scénarios dans un seul test kafka.
- Ne pas nettoyer topics/données entre tests.

**Relance recruteur probable**
"Comment gardes-tu ces tests rapides et stables ?"

### P1B-Q77 - Anti-flaky tests en CI

**Question piège**
"Un test flaky est-il acceptable s’il passe à la relance ?"

### Question simple (ou définition)

**Question**
"Anti-flaky tests en CI ?"

**Réponse courte**
"Un test flaky est un défaut de qualité du pipeline. Il dégrade la confiance et masque des régressions réelles."

**Réponse senior**
"Identifier cause racine : timing, data race, dépendance externe. Isoler tests non déterministes et corriger rapidement. Supprimer sleep arbitraires, utiliser synchronisation explicite. Stabiliser fixtures et jeux de données. Traiter le flaky rate comme métrique d'équipe."

---

**Réponse courte**
Non. Un test flaky est un défaut de qualité du pipeline. Il dégrade la confiance et masque des régressions réelles.

**Réponse senior**
- Identifier cause racine: timing, data race, dépendance externe.
- Isoler tests non déterministes et corriger rapidement.
- Supprimer `sleep` arbitraires, utiliser synchronisation explicite.
- Stabiliser fixtures et jeux de données.
- Traiter le flaky rate comme métrique d’équipe.

**Exemple réel (e-commerce)**
Tests checkout intermittents à cause d’horloge système différente entre runners. Passage à horloge injectée a supprimé l’instabilité.

**Exemple code (implémentation)**
```java
public class TimeProvider {
	private final Clock clock;
	public TimeProvider(Clock clock) { this.clock = clock; }
	public Instant now() { return Instant.now(clock); }
}

// Test
Clock fixedClock = Clock.fixed(Instant.parse("2026-04-15T10:00:00Z"), ZoneOffset.UTC);
assertThat(new TimeProvider(fixedClock).now()).isEqualTo(Instant.parse("2026-04-15T10:00:00Z"));
```

**Erreurs fréquentes**
- Ignorer flaky tests en les marquant “quarantine” trop longtemps.
- Dépendre d’API externes non mockées en CI.

**Relance recruteur probable**
"Comment mets-tu une politique d’élimination des flakies ?"

### P1B-Q78 - Profiling performance: CPU, mémoire, contention

**Question piège**
"Tu regardes quoi en premier quand p99 explose ?"

### Question simple (ou définition)

**Question**
"Profiling performance : CPU, mémoire, contention ?"

**Réponse courte**
"Je corrèle latence p99 avec saturation CPU, pression mémoire/GC et contention threads/locks. Ensuite je profile précisément la zone suspecte."

**Réponse senior**
"Commencer par symptôme client, pas seulement métriques système. Identifier bottleneck dominant : CPU, I/O, lock, GC. Utiliser JFR, async-profiler, traces applicatives. Vérifier effet des dépendances externes. Boucle optimisation : hypothèse, changement minimal, re-mesure."

---

**Réponse courte**
Je corrèle latence p99 avec saturation CPU, pression mémoire/GC et contention threads/locks. Ensuite je profile précisément la zone suspecte.

**Réponse senior**
- Commencer par symptôme client, pas seulement métriques système.
- Identifier bottleneck dominant: CPU, I/O, lock, GC.
- Utiliser JFR, async-profiler, traces applicatives.
- Vérifier effet des dépendances externes.
- Boucle optimisation: hypothèse, changement minimal, re-mesure.

**Exemple réel (e-commerce)**
P99 checkout due à lock contention sur cache local, non à CPU global. Refactor lock granulaire a amélioré le SLA.

**Exemple code (implémentation)**
```bash
jcmd <pid> JFR.start name=perf duration=120s filename=perf.jfr
jcmd <pid> Thread.print -l > thread-dump.txt
```

**Erreurs fréquentes**
- Optimiser sans baseline.
- Se focaliser sur la moyenne au lieu de p99.

**Relance recruteur probable**
"Comment valides-tu que l’optimisation tient sous charge réelle ?"

### P1B-Q79 - SLI/SLO et error budget en pratique

**Question piège**
"Comment utilises-tu réellement l’error budget dans une équipe produit ?"

### Question simple (ou définition)

**Question**
"SLI/SLO et error budget en pratique ?"

**Réponse courte**
"L'error budget guide l'arbitrage entre vitesse de livraison et stabilité. Si budget consommé trop vite, on priorise fiabilité et dette opérationnelle."

**Réponse senior**
"Définir SLI mesurables côté utilisateur (latence succès checkout). Fixer SLO réalistes selon impact business. Suivre burn rate et alertes multi-fenêtres. Intégrer budget aux décisions roadmap/releases. Créer une culture d'apprentissage post-incident."

---

**Réponse courte**
L’error budget guide l’arbitrage entre vitesse de livraison et stabilité. Si budget consommé trop vite, on priorise fiabilité et dette opérationnelle.

**Réponse senior**
- Définir SLI mesurables côté utilisateur (latence succès checkout).
- Fixer SLO réalistes selon impact business.
- Suivre burn rate et alertes multi-fenêtres.
- Intégrer budget aux décisions roadmap/releases.
- Créer une culture d’apprentissage post-incident.

**Exemple réel (e-commerce)**
Dépassement budget sur paiement: freeze des nouvelles features pendant une semaine, focus résilience PSP.

**Exemple code (implémentation)**
```java
public record SloStatus(String sliName, double target, double current, double remainingErrorBudget) {}

public class ErrorBudgetService {
	public SloStatus compute(double target, double current) {
		double budget = Math.max(0.0, target - current);
		return new SloStatus("checkout_success_rate", target, current, budget);
	}
}
```

**Erreurs fréquentes**
- SLO non alignés au ressenti utilisateur.
- Ignorer le budget dans les décisions produit.

**Relance recruteur probable**
"Quel burn rate déclenche un arrêt de déploiement ?"

### P1B-Q80 - Incident drill et postmortem orienté action

**Question piège**
"Comment faire un postmortem utile et non politique ?"

### Question simple (ou définition)

**Question**
"Incident drill et postmortem orienté action ?"

**Réponse courte**
"Postmortem blameless, centré faits, timeline, causes systémiques et actions mesurables avec owner/date. Le but est d'améliorer le système, pas de trouver un coupable."

**Réponse senior**
"Décrire impact client et métriques. Reconstituer timeline avec logs/traces. Identifier causes techniques et organisationnelles. Définir actions préventives priorisées par risque. Vérifier exécution des actions dans le temps."

---

**Réponse courte**
Postmortem blameless, centré faits, timeline, causes systémiques et actions mesurables avec owner/date. Le but est d’améliorer le système, pas de trouver un coupable.

**Réponse senior**
- Décrire impact client et métriques.
- Reconstituer timeline avec logs/traces.
- Identifier causes techniques et organisationnelles.
- Définir actions préventives priorisées par risque.
- Vérifier exécution des actions dans le temps.

**Exemple réel (e-commerce)**
Incident double paiement: postmortem a mené à l’implémentation clé idempotence + tests de chaos PSP.

**Exemple code (implémentation)**
```java
public record PostmortemAction(String title, String owner, LocalDate dueDate, String successMetric) {}

public class Postmortem {
	private final List<PostmortemAction> actions = new ArrayList<>();
	public void addAction(PostmortemAction action) { actions.add(action); }
}
```

**Erreurs fréquentes**
- Actions vagues sans owner ni échéance.
- Oublier de mesurer l’effet des actions correctives.

**Relance recruteur probable**
"Comment suis-tu l’efficacité des actions post-incident à 30/60 jours ?"

---

## Pack P2 - Lot 1/2 (10 questions)

### P2-Q81 - Angular 10 vs 14+: différences qui comptent en entretien

**Question piège**
"Tu as fait Angular 10. Qu’est-ce qui change vraiment en Angular 14+ ?"

### Question simple (ou définition)

**Question**
"Angular 10 vs 14+ : différences qui comptent en entretien ?"

**Réponse courte**
"Angular 14+ apporte typed forms, standalone APIs (puis maturité accrue), améliorations build/perf et DX. L'impact principal est qualité de typage, modularité et simplification progressive de l'architecture."

**Réponse senior**
"Typed forms réduisent bugs runtime formulaires. Standalone components diminuent dépendance aux NgModules. Outils build et diagnostics plus robustes. Migration graduelle possible sans réécriture totale. En entretien, l'important est de montrer stratégie de migration réaliste."

---

**Réponse courte**
Angular 14+ apporte typed forms, standalone APIs (puis maturité accrue), améliorations build/perf et DX. L’impact principal est qualité de typage, modularité et simplification progressive de l’architecture.

**Réponse senior**
- Typed forms réduisent bugs runtime formulaires.
- Standalone components diminuent dépendance aux NgModules.
- Outils build et diagnostics plus robustes.
- Migration graduelle possible sans réécriture totale.
- En entretien, l’important est de montrer stratégie de migration réaliste.

**Exemple réel (e-commerce)**
Migration progressive d’un front checkout Angular 10 vers 14+ en priorisant modules critiques formulaire paiement.

**Exemple code (implémentation)**
```ts
type CheckoutForm = {
	email: FormControl<string>;
	quantity: FormControl<number>;
};

const form = new FormGroup<CheckoutForm>({
	email: new FormControl('', { nonNullable: true }),
	quantity: new FormControl(1, { nonNullable: true }),
});
```

**Erreurs fréquentes**
- Migration big bang front sans plan de rollback.
- Ignorer la compatibilité librairies tierces.

**Relance recruteur probable**
"Comment priorises-tu les écrans à migrer en premier ?"

### P2-Q82 - Standalone components: intérêt et migration progressive

**Question piège**
"Les standalone components remplacent-ils totalement NgModules ?"

### Question simple (ou définition)

**Question**
"Standalone components : intérêt et migration progressive ?"

**Réponse courte**
"Ils réduisent fortement le besoin de NgModules, mais dans une migration réelle on coexiste souvent un temps avec les deux modèles."

**Réponse senior**
"Standalone simplifie la composition et le lazy loading. Réduit la complexité cognitive des modules globaux. Migration incrémentale écran par écran. Bonne pratique : garder conventions projet claires. Mesurer impact build et bundle après migration."

---

**Réponse courte**
Ils réduisent fortement le besoin de NgModules, mais dans une migration réelle on coexiste souvent un temps avec les deux modèles.

**Réponse senior**
- Standalone simplifie la composition et le lazy loading.
- Réduit la complexité cognitive des modules globaux.
- Migration incrémentale écran par écran.
- Bonne pratique: garder conventions projet claires.
- Mesurer impact build et bundle après migration.

**Exemple réel (e-commerce)**
Le tunnel checkout a été converti en standalone pour accélérer onboarding des nouveaux devs front.

**Exemple code (implémentation)**
```ts
@Component({
	selector: 'app-checkout-summary',
	standalone: true,
	imports: [CommonModule],
	template: `<h2>Résumé</h2><p>Total: {{ total }}</p>`,
})
export class CheckoutSummaryComponent {
	@Input() total = 0;
}
```

**Erreurs fréquentes**
- Mélanger conventions standalone et module sans ligne directrice.
- Dupliquer imports partout sans centralisation raisonnable.

**Relance recruteur probable**
"Quel plan de migration proposerais-tu sur 3 sprints ?"

### P2-Q83 - Change detection: Default vs OnPush

**Question piège**
"OnPush améliore toujours les performances ?"

### Question simple (ou définition)

**Question**
"Change detection : Default vs OnPush ?"

**Réponse courte**
"Pas automatiquement. OnPush améliore souvent perf si les flux de données sont propres et immuables, mais peut introduire des bugs d'UI non rafraîchie si mal maîtrisé."

**Réponse senior**
"Default vérifie plus large, plus simple mais coûteux. OnPush déclenche sur changement de référence, events, async pipe. Favorise architecture immuable et predictible. Nécessite discipline sur mutation d'objets. Profiler avant/après pour valider gain réel."

---

**Réponse courte**
Pas automatiquement. OnPush améliore souvent perf si les flux de données sont propres et immuables, mais peut introduire des bugs d’UI non rafraîchie si mal maîtrisé.

**Réponse senior**
- Default vérifie plus large, plus simple mais coûteux.
- OnPush déclenche sur changement de référence, events, async pipe.
- Favorise architecture immuable et predictible.
- Nécessite discipline sur mutation d’objets.
- Profiler avant/après pour valider gain réel.

**Exemple réel (e-commerce)**
Liste de produits 300+ items: passage OnPush + trackBy a réduit le coût de rendu lors du filtrage.

**Exemple code (implémentation)**
```ts
@Component({
	selector: 'app-product-list',
	template: `
		<div *ngFor="let p of products; trackBy: trackBySku">{{ p.name }}</div>
	`,
	changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ProductListComponent {
	@Input() products: { sku: string; name: string }[] = [];
	trackBySku = (_: number, p: { sku: string }) => p.sku;
}
```

**Erreurs fréquentes**
- Muter les objets en place avec OnPush.
- Oublier trackBy sur grandes listes.

**Relance recruteur probable**
"Quand gardes-tu volontairement Default ?"

### P2-Q84 - RxJS en Angular: switchMap, mergeMap, exhaustMap

**Question piège**
"Quel opérateur pour une recherche avec autocomplete et pourquoi ?"

### Question simple (ou définition)

**Question**
"RxJS en Angular : switchMap, mergeMap, exhaustMap ?"

**Réponse courte**
"switchMap est généralement le bon choix car il annule les requêtes précédentes et garde seulement la plus récente."

**Réponse senior**
"switchMap : dernier événement gagne, idéal typeahead. mergeMap : concurrence utile pour opérations indépendantes. exhaustMap : ignore nouveaux triggers tant que l'action courante n'est pas finie. Choix dépend sémantique métier des interactions UI. Ajouter debounce/distinct pour réduire bruit réseau."

---

**Réponse courte**
`switchMap` est généralement le bon choix car il annule les requêtes précédentes et garde seulement la plus récente.

**Réponse senior**
- `switchMap`: dernier événement gagne, idéal typeahead.
- `mergeMap`: concurrence utile pour opérations indépendantes.
- `exhaustMap`: ignore nouveaux triggers tant que l’action courante n’est pas finie.
- Choix dépend sémantique métier des interactions UI.
- Ajouter debounce/distinct pour réduire bruit réseau.

**Exemple réel (e-commerce)**
Barre de recherche catalogue: `switchMap` a supprimé réponses obsolètes affichées à l’utilisateur.

**Exemple code (implémentation)**
```ts
this.results$ = this.searchControl.valueChanges.pipe(
	debounceTime(250),
	distinctUntilChanged(),
	switchMap(query => this.api.searchProducts(query ?? ''))
);
```

**Erreurs fréquentes**
- `mergeMap` sur recherche interactive provoquant race conditions visuelles.
- Oublier cancellation côté backend quand possible.

**Relance recruteur probable**
"Donne un cas concret où `exhaustMap` est préférable."

### P2-Q85 - State management: service local vs NgRx vs signals

**Question piège**
"Faut-il NgRx systématiquement sur un projet Angular senior ?"

### Question simple (ou définition)

**Question**
"State management : service local vs NgRx vs signals ?"

**Réponse courte**
"Non. Le choix dépend de la complexité d'état, du besoin de traçabilité et de la taille d'équipe. Un service local suffit souvent pour des features isolées."

**Réponse senior**
"Service local : simple, rapide, faible coût. NgRx : excellent pour état global complexe, debug time-travel, discipline. Signals : modèle réactif ergonomique pour certains usages. Décision par domaine fonctionnel, pas par mode. Mélange possible : global store + états locaux."

---

**Réponse courte**
Non. Le choix dépend de la complexité d’état, du besoin de traçabilité et de la taille d’équipe. Un service local suffit souvent pour des features isolées.

**Réponse senior**
- Service local: simple, rapide, faible coût.
- NgRx: excellent pour état global complexe, debug time-travel, discipline.
- Signals: modèle réactif ergonomique pour certains usages.
- Décision par domaine fonctionnel, pas par mode.
- Mélange possible: global store + états locaux.

**Exemple réel (e-commerce)**
Store global pour panier/auth; état local pour formulaire d’adresse checkout.

**Exemple code (implémentation)**
```ts
@Injectable({ providedIn: 'root' })
export class CartStateService {
	private readonly _items = signal<{ sku: string; qty: number }[]>([]);
	readonly items = computed(() => this._items());

	addItem(sku: string, qty: number): void {
		this._items.update(items => [...items, { sku, qty }]);
	}
}
```

**Erreurs fréquentes**
- Introduire NgRx sans besoin réel.
- Stocker des états purement éphémères dans le store global.

**Relance recruteur probable**
"Quels critères te font migrer d’un service local vers store global ?"

### P2-Q86 - Sécurité front: XSS, CSRF, stockage tokens

**Question piège**
"Tu stockes les tokens où dans une SPA Angular ?"

### Question simple (ou définition)

**Question**
"Sécurité front : XSS, CSRF, stockage tokens ?"

**Réponse courte**
"Je minimise l'exposition : access token court en mémoire, refresh token via mécanisme sécurisé (souvent cookie HttpOnly via BFF). J'évite le stockage persistant non nécessaire."

**Réponse senior**
"XSS est la menace majeure pour tokens côté front. Eviter localStorage pour secrets longue durée. CSP, sanitization, dépendances front auditées. CSRF concerne surtout auth cookie implicite. Stratégie auth doit être cohérente front + backend."

---

**Réponse courte**
Je minimise l’exposition: access token court en mémoire, refresh token via mécanisme sécurisé (souvent cookie HttpOnly via BFF). J’évite le stockage persistant non nécessaire.

**Réponse senior**
- XSS est la menace majeure pour tokens côté front.
- Eviter localStorage pour secrets longue durée.
- CSP, sanitization, dépendances front auditées.
- CSRF concerne surtout auth cookie implicite.
- Stratégie auth doit être cohérente front + backend.

**Exemple réel (e-commerce)**
Backoffice Angular a basculé vers BFF pour réduire surface d’attaque des tokens côté navigateur.

**Exemple code (implémentation)**
```ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
	const token = sessionStorage.getItem('access_token');
	const authReq = token
		? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
		: req;
	return next(authReq);
};
```

**Erreurs fréquentes**
- Garder refresh token longue durée en localStorage.
- Ignorer CSP et audit dépendances NPM.

**Relance recruteur probable**
"Quelle stratégie recommandes-tu entre SPA pure et BFF ?"

### P2-Q87 - Lazy loading et architecture modulaire front

**Question piège**
"Comment réduire le time-to-interactive sur un front Angular volumineux ?"

### Question simple (ou définition)

**Question**
"Lazy loading et architecture modulaire front ?"

**Réponse courte**
"Je découpe par features lazy-loaded, j'optimise bundles critiques, et je charge progressivement les zones non essentielles."

**Réponse senior**
"Feature modules/routes lazy pour réduire bundle initial. Préchargement sélectif selon parcours utilisateur. Analyse bundle (source-map explorer). Shared libs sans sur-couplage. Contrôle des dépendances lourdes non tree-shakables."

---

**Réponse courte**
Je découpe par features lazy-loaded, j’optimise bundles critiques, et je charge progressivement les zones non essentielles.

**Réponse senior**
- Feature modules/routes lazy pour réduire bundle initial.
- Préchargement sélectif selon parcours utilisateur.
- Analyse bundle (source-map explorer).
- Shared libs sans sur-couplage.
- Contrôle des dépendances lourdes non tree-shakables.

**Exemple réel (e-commerce)**
Marketplace multifeature: lazy loading des écrans vendeur a réduit le poids initial côté client B2C.

**Exemple code (implémentation)**
```ts
export const routes: Routes = [
	{
		path: 'seller',
		loadChildren: () => import('./seller/seller.routes').then(m => m.SELLER_ROUTES),
	},
	{
		path: 'checkout',
		loadChildren: () => import('./checkout/checkout.routes').then(m => m.CHECKOUT_ROUTES),
	},
];
```

**Erreurs fréquentes**
- Mettre trop de dépendances dans le shell initial.
- Ne pas mesurer l’impact réel du lazy loading.

**Relance recruteur probable**
"Comment choisis-tu ce qui doit rester dans le bundle principal ?"

### P2-Q88 - Tests Angular: unitaires, composants, intégration

**Question piège**
"Pourquoi uniquement des tests e2e UI est insuffisant ?"

### Question simple (ou définition)

**Question**
"Tests Angular : unitaires, composants, intégration ?"

**Réponse courte**
"Parce que les E2E sont lents et fragiles. Une stratégie saine combine unitaires rapides, tests composants, et quelques E2E critiques."

**Réponse senior**
"Unitaires pour logique pure/services. Component tests pour interaction template + state. Intégration front-back via contrats/mock server. E2E limités aux parcours métier essentiels. Garder feedback cycle court pour productivité équipe."

---

**Réponse courte**
Parce que les E2E sont lents et fragiles. Une stratégie saine combine unitaires rapides, tests composants, et quelques E2E critiques.

**Réponse senior**
- Unitaires pour logique pure/services.
- Component tests pour interaction template + state.
- Intégration front-back via contrats/mock server.
- E2E limités aux parcours métier essentiels.
- Garder feedback cycle court pour productivité équipe.

**Exemple réel (e-commerce)**
Bug de calcul panier détecté par test unitaire service avant qu’il ne devienne incident UI.

**Exemple code (implémentation)**
```ts
describe('CartService', () => {
	it('should compute total', () => {
		const service = new CartService();
		service.add({ sku: 'SKU-1', qty: 2, price: 10 });
		expect(service.total()).toBe(20);
	});
});
```

**Erreurs fréquentes**
- Trop de tests snapshot peu signifiants.
- Absence de tests sur chemins d’erreur UX.

**Relance recruteur probable**
"Quel ratio de tests recommandes-tu côté front ?"

### P2-Q89 - Accessibilité et Web Vitals

**Question piège**
"Pourquoi accessibilité et perf doivent être traitées ensemble ?"

### Question simple (ou définition)

**Question**
"Accessibilité et Web Vitals ?"

**Réponse courte**
"Parce qu'une interface accessible et performante améliore directement l'expérience utilisateur et la conversion. Les deux sont des exigences produit, pas des bonus."

**Réponse senior**
"Accessibilité : navigation clavier, labels, contrastes, semantics. Perf : LCP, CLS, INP suivis en continu. CI checks automatisés (lint a11y, Lighthouse budgets). Gains business : SEO, conversion, support réduit. Intégrer ces critères dans Definition of Done."

---

**Réponse courte**
Parce qu’une interface accessible et performante améliore directement l’expérience utilisateur et la conversion. Les deux sont des exigences produit, pas des bonus.

**Réponse senior**
- Accessibilité: navigation clavier, labels, contrastes, semantics.
- Perf: LCP, CLS, INP suivis en continu.
- CI checks automatisés (lint a11y, Lighthouse budgets).
- Gains business: SEO, conversion, support réduit.
- Intégrer ces critères dans Definition of Done.

**Exemple réel (e-commerce)**
Optimisation LCP page produit + correction des labels formulaire a augmenté la complétion checkout mobile.

**Exemple code (implémentation)**
```html
<label for="email">Email</label>
<input id="email" type="email" aria-required="true" />

<button type="submit" aria-label="Valider la commande">Commander</button>
```

**Erreurs fréquentes**
- Corriger a11y uniquement en phase finale.
- Piloter perf sans métriques terrain (RUM).

**Relance recruteur probable**
"Quels seuils Web Vitals vises-tu en e-commerce mobile ?"

### P2-Q90 - Full-stack design interview: Angular + Spring + Kafka

**Question piège**
"Comment relies-tu un front Angular réactif à un backend événementiel sans UX incohérente ?"

### Question simple (ou définition)

**Question**
"Full-stack design interview : Angular + Spring + Kafka ?"

**Réponse courte**
"Je combine appels synchrones pour feedback immédiat et événements asynchrones pour états différés, avec un modèle UI explicite des statuts intermédiaires."

**Réponse senior**
"Front envoie commande, reçoit ack immédiat. Backend publie événements de progression (paiement, expédition). Front rafraîchit via polling court/SSE/WebSocket selon besoin. Gestion explicite des états pending/confirmed/failed. Contrat de statut partagé front-back pour éviter ambiguïtés."

---

**Réponse courte**
Je combine appels synchrones pour feedback immédiat et événements asynchrones pour états différés, avec un modèle UI explicite des statuts intermédiaires.

**Réponse senior**
- Front envoie commande, reçoit ack immédiat.
- Backend publie événements de progression (paiement, expédition).
- Front rafraîchit via polling court/SSE/WebSocket selon besoin.
- Gestion explicite des états pending/confirmed/failed.
- Contrat de statut partagé front-back pour éviter ambiguïtés.

**Exemple réel (e-commerce)**
Commande acceptée puis paiement asynchrone: UI affiche "En cours de confirmation" au lieu d’un faux succès immédiat.

**Exemple code (implémentation)**
```ts
this.checkoutApi.placeOrder(payload).pipe(
	switchMap(ack => this.orderApi.watchStatus(ack.orderId))
).subscribe(status => {
	this.uiState.set(status);
});
```

**Erreurs fréquentes**
- UX basée sur hypothèse de succès immédiat.
- Contrats de statut non versionnés entre front et back.

**Relance recruteur probable**
"Comment gères-tu les états bloqués longtemps côté UI ?"

---

## Pack P2 - Lot 2/2 (10 questions)

### P2-Q91 - Kafka internals: partitions, consumer groups, rebalancing

**Question piège**
"Pourquoi augmenter les consumers ne scale pas toujours ?"

### Question simple (ou définition)

**Question**
"Kafka internals : partitions, consumer groups, rebalancing ?"

**Réponse courte**
"Parce que le parallélisme maximal est borné par le nombre de partitions. Au-delà, des consumers restent inactifs dans le même group."

**Réponse senior**
"Throughput lié à partitionnement et clé de distribution. Rebalancing entraîne pauses temporaires. Coopérative rebalancing réduit impact si bien configurée. Monitorer lag par partition et skew de trafic. Dimensionner partitions selon croissance future, pas seulement charge actuelle."

---

**Réponse courte**
Parce que le parallélisme maximal est borné par le nombre de partitions. Au-delà, des consumers restent inactifs dans le même group.

**Réponse senior**
- Throughput lié à partitionnement et clé de distribution.
- Rebalancing entraîne pauses temporaires.
- Coopérative rebalancing réduit impact si bien configurée.
- Monitorer lag par partition et skew de trafic.
- Dimensionner partitions selon croissance future, pas seulement charge actuelle.

**Exemple réel (e-commerce)**
Topic commandes avec 6 partitions et 12 consumers: la moitié ne traitait rien, latence inchangée.

**Exemple code (implémentation)**
```java
@KafkaListener(topics = "orders", groupId = "order-processors")
public void consumeOrder(String payload,
						 @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
						 @Header(KafkaHeaders.OFFSET) long offset) {
	// process message
}
```

**Erreurs fréquentes**
- Nombre de consumers supérieur aux partitions sans justification.
- Ignorer les effets de rebalancing en production.

**Relance recruteur probable**
"Comment choisis-tu le nombre initial de partitions ?"

### P2-Q92 - Delivery semantics: at-most, at-least, exactly-once

**Question piège**
"Exactly-once signifie zéro doublon partout ?"

### Question simple (ou définition)

**Question**
"Delivery semantics : at-most, at-least, exactly-once ?"

**Réponse courte**
"Non, pas automatiquement bout en bout. Exactly-once Kafka couvre un périmètre précis; il faut quand même idempotence applicative et design robuste côté consommateurs."

**Réponse senior**
"At-most-once : pertes possibles, pas de doublons. At-least-once : pas de perte, doublons possibles. Exactly-once : coordination producer+broker+transaction dans certains cas. Le vrai enjeu est la sémantique métier finalisée. Combiner garanties broker avec idempotence métier."

---

**Réponse courte**
Non, pas automatiquement bout en bout. Exactly-once Kafka couvre un périmètre précis; il faut quand même idempotence applicative et design robuste côté consommateurs.

**Réponse senior**
- At-most-once: pertes possibles, pas de doublons.
- At-least-once: pas de perte (dans le périmètre), doublons possibles.
- Exactly-once: coordination producer+broker+transaction dans certains cas.
- Le vrai enjeu est la sémantique métier finalisée.
- Combiner garanties broker avec idempotence métier.

**Exemple réel (e-commerce)**
Paiement traité deux fois malgré at-least-once, résolu par clé idempotence côté paiement.

**Exemple code (implémentation)**
```properties
spring.kafka.producer.acks=all
spring.kafka.producer.properties.enable.idempotence=true
spring.kafka.producer.properties.max.in.flight.requests.per.connection=5
spring.kafka.consumer.enable-auto-commit=false
```

**Erreurs fréquentes**
- Confondre garanties transport et garanties métier.
- Valider uniquement “message reçu” sans validation effet métier.

**Relance recruteur probable**
"Quel mode choisis-tu pour un flux de facturation ?"

### P2-Q93 - Consumers idempotents et déduplication

**Question piège**
"Comment assures-tu qu’un même event ne décrémente pas le stock 2 fois ?"

### Question simple (ou définition)

**Question**
"Consumers idempotents et déduplication ?"

**Réponse courte**
"Avec une clé d'idempotence (eventId ou aggregateVersion) persistée et vérifiée avant application de l'effet métier."

**Réponse senior**
"Vérifier table de processed-events avant traitement. Transaction locale : check+apply+mark processed atomique. TTL/archivage de dédup selon volumétrie. Résilience au replay volontaire. Important pour webhooks et reprocessing manuel."

---

**Réponse courte**
Avec une clé d’idempotence (eventId ou aggregateVersion) persistée et vérifiée avant application de l’effet métier.

**Réponse senior**
- Vérifier table de processed-events avant traitement.
- Transaction locale: check+apply+mark processed atomique.
- TTL/archivage de dédup selon volumétrie.
- Résilience au replay volontaire.
- Important pour webhooks et reprocessing manuel.

**Exemple réel (e-commerce)**
Replay d’événements commandes après incident: aucune double réservation grâce à table de dédup.

**Exemple code (implémentation)**
```java
@Transactional
public void handle(OrderPlacedEvent event) {
	if (processedEventRepository.existsById(event.eventId())) {
		return;
	}
	inventoryService.reserve(event.orderId(), event.items());
	processedEventRepository.save(new ProcessedEvent(event.eventId(), Instant.now()));
}
```

**Erreurs fréquentes**
- Dédup en mémoire seulement.
- Marquer processed avant effet métier réussi.

**Relance recruteur probable**
"Comment gères-tu l’explosion de la table de dédup ?"

### P2-Q94 - Ordering guarantees et hot partitions

**Question piège**
"Kafka garantit l’ordre global du topic ?"

### Question simple (ou définition)

**Question**
"Ordering guarantees et hot partitions ?"

**Réponse courte**
"Non, l'ordre est garanti par partition, pas globalement sur tout le topic."

**Réponse senior**
"Clé bien choisie = ordre pour une entité donnée. Hot key peut saturer une partition unique. Stratégies : clé composite, sharding logique, batching. Compromis entre ordering strict et parallélisme. Documenter explicitement la granularité d'ordre."

---

**Réponse courte**
Non, l’ordre est garanti par partition, pas globalement sur tout le topic.

**Réponse senior**
- Clé bien choisie = ordre pour une entité donnée.
- Hot key peut saturer une partition unique.
- Stratégies: clé composite, sharding logique, batching.
- Compromis entre ordering strict et parallélisme.
- Documenter explicitement la granularité d’ordre.

**Exemple réel (e-commerce)**
Tous les événements promo envoyés avec même clé “promo” ont créé hot partition et retard global.

**Exemple code (implémentation)**
```java
public void publishOrderEvent(String orderId, String payload) {
	kafkaTemplate.send("order-events", orderId, payload); // order guaranteed per orderId
}
```

**Erreurs fréquentes**
- Clé aléatoire quand un ordre métier est requis.
- Clé unique globale causant hot partition.

**Relance recruteur probable**
"Comment diagnostiques-tu une partition chaude ?"

### P2-Q95 - Schéma events et évolution

**Question piège**
"Comment fais-tu évoluer un event sans casser les consumers existants ?"

### Question simple (ou définition)

**Question**
"Schéma events et évolution ?"

**Réponse courte**
"Avec des règles de compatibilité de schéma (backward/forward), versionnement maîtrisé et déploiement coordonné producer/consumer."

**Réponse senior**
"Utiliser schema registry et mode de compatibilité adapté. Favoriser changements backward compatibles (ajout de champ optionnel). Eviter suppressions brutales de champs consommés. Monitorer erreurs de désérialisation en prod. Plan de migration progressif multi-consumers."

---

**Réponse courte**
Avec des règles de compatibilité de schéma (backward/forward), versionnement maîtrisé et déploiement coordonné producer/consumer.

**Réponse senior**
- Utiliser schema registry et mode de compatibilité adapté.
- Favoriser changements backward compatibles (ajout de champ optionnel).
- Eviter suppressions brutales de champs consommés.
- Monitorer erreurs de désérialisation en prod.
- Plan de migration progressif multi-consumers.

**Exemple réel (e-commerce)**
Ajout d’un champ `channel` sur événement commande sans casser consumers legacy grâce au schéma compatible.

**Exemple code (implémentation)**
```java
public record OrderPlacedV2(
	String eventId,
	String orderId,
	String customerId,
	String channel // nouveau champ optionnel côté consumer legacy
) {}
```

**Erreurs fréquentes**
- Changer type d’un champ sans stratégie de migration.
- Ne pas tester compatibilité croisée versions.

**Relance recruteur probable**
"Quelle politique de compatibilité choisis-tu et pourquoi ?"

### P2-Q96 - DDD + Kafka: domaine vs intégration

**Question piège**
"Un event Kafka est-il forcément un événement de domaine ?"

### Question simple (ou définition)

**Question**
"DDD + Kafka : domaine vs intégration ?"

**Réponse courte**
"Non. Un événement de domaine exprime un fait métier interne; un événement d'intégration est souvent une vue adaptée pour d'autres contextes."

**Réponse senior**
"Domaine : riche, contextuel, destiné à la cohérence interne. Intégration : stable, contractuel, orienté inter-systèmes. Mapping explicite entre les deux via anti-corruption/translator. Eviter de publier directement des objets internes sensibles. Gouverner les contrats d'intégration séparément."

---

**Réponse courte**
Non. Un événement de domaine exprime un fait métier interne; un événement d’intégration est souvent une vue adaptée pour d’autres contextes.

**Réponse senior**
- Domaine: riche, contextuel, destiné à la cohérence interne.
- Intégration: stable, contractuel, orienté inter-systèmes.
- Mapping explicite entre les deux via anti-corruption/translator.
- Eviter de publier directement des objets internes sensibles.
- Gouverner les contrats d’intégration séparément.

**Exemple réel (e-commerce)**
`OrderPaid` domaine interne transformé en `OrderPaymentConfirmedIntegrationEvent` pour logistique et BI.

**Exemple code (implémentation)**
```java
public record OrderPaidDomainEvent(String orderId, BigDecimal amount, Instant occurredAt) {}
public record OrderPaymentConfirmedIntegrationEvent(String orderId, String status, String currency) {}

public class EventTranslator {
	public OrderPaymentConfirmedIntegrationEvent toIntegration(OrderPaidDomainEvent e) {
		return new OrderPaymentConfirmedIntegrationEvent(e.orderId(), "CONFIRMED", "EUR");
	}
}
```

**Erreurs fréquentes**
- Coupler le modèle interne au contrat externe.
- Publier des champs confidentiels non nécessaires.

**Relance recruteur probable**
"Comment gères-tu versioning différent domaine/intégration ?"

### P2-Q97 - TDD avancé: property-based et mutation testing

**Question piège**
"À quoi sert mutation testing si ta couverture est déjà haute ?"

### Question simple (ou définition)

**Question**
"TDD avancé : property-based et mutation testing ?"

**Réponse courte**
"La couverture dit ce qui est exécuté, pas la qualité des assertions. Mutation testing vérifie si les tests détectent réellement des erreurs logiques."

**Réponse senior**
"Property-based : valider invariants sur larges espaces d'entrée. Mutation testing : mesurer robustesse des tests. Utiles pour logique de pricing, taxation, règles complexes. Coût calcul important, à cibler sur modules critiques. Complément puissant aux tests exemples classiques."

---

**Réponse courte**
La couverture dit ce qui est exécuté, pas la qualité des assertions. Mutation testing vérifie si les tests détectent réellement des erreurs logiques.

**Réponse senior**
- Property-based: valider invariants sur larges espaces d’entrée.
- Mutation testing: mesurer robustesse des tests.
- Utiles pour logique de pricing, taxation, règles complexes.
- Coût calcul important, à cibler sur modules critiques.
- Complément puissant aux tests exemples classiques.

**Exemple réel (e-commerce)**
Moteur de remises affichait 95% couverture, mais mutation score faible; ajout de propriétés invariantes a évité bugs de bord.

**Exemple code (implémentation)**
```java
@Property
void totalShouldNeverBeNegative(@ForAll @IntRange(min = 1, max = 1000) int amount) {
	BigDecimal total = PricingRules.applyDiscount(new BigDecimal(amount));
	Assertions.assertTrue(total.compareTo(BigDecimal.ZERO) >= 0);
}
```

**Erreurs fréquentes**
- Utiliser mutation testing sur toute la codebase sans ciblage.
- Écrire des propriétés trop triviales.

**Relance recruteur probable**
"Quels modules cibles-tu en premier pour mutation testing ?"

### P2-Q98 - Leadership senior: mentoring, review, incidents

**Question piège**
"Comment démontres-tu ton niveau senior au-delà du code ?"

### Question simple (ou définition)

**Question**
"Leadership senior : mentoring, review, incidents ?"

**Réponse courte**
"Par impact collectif : mentoring, standards de revue, fiabilité opérationnelle et capacité à faire monter l'équipe en autonomie."

**Réponse senior**
"Code review orientée risque et transfert de connaissance. Mentoring structuré avec objectifs concrets. Prise en charge incidents et amélioration postmortem. Arbitrage dette/feature avec vision produit. Construction d'une culture engineering durable."

---

**Réponse courte**
Par impact collectif: mentoring, standards de revue, fiabilité opérationnelle et capacité à faire monter l’équipe en autonomie.

**Réponse senior**
- Code review orientée risque et transfert de connaissance.
- Mentoring structuré avec objectifs concrets.
- Prise en charge incidents et amélioration postmortem.
- Arbitrage dette/feature avec vision produit.
- Construction d’une culture engineering durable.

**Exemple réel (e-commerce)**
Mise en place de revues orientées sécurité/p95 a réduit incidents prod et accéléré onboarding.

**Exemple code (implémentation)**
```java
public record ReviewChecklist(
	boolean securityChecked,
	boolean performanceChecked,
	boolean testCoverageAdequate,
	boolean observabilityIncluded
) {}

public class SeniorReviewPolicy {
	public ReviewChecklist defaultChecklist() {
		return new ReviewChecklist(true, true, true, true);
	}
}
```

**Erreurs fréquentes**
- Se limiter à corriger syntaxe/style.
- Ne pas expliciter les décisions en review.

**Relance recruteur probable**
"Comment gères-tu un désaccord technique fort en équipe ?"

### P2-Q99 - Négociation des trade-offs avec produit et sécurité

**Question piège**
"Que fais-tu quand produit veut livrer vite et sécurité bloque ?"

### Question simple (ou définition)

**Question**
"Négociation des trade-offs avec produit et sécurité ?"

**Réponse courte**
"Je transforme le conflit en arbitrage explicite risque/valeur avec options graduées, critères de mitigation et validation partagée."

**Réponse senior**
"Exposer risques avec impact business concret. Proposer options : full fix, mitigation temporaire, feature flag. Définir garde-fous et date de régularisation. Documenter décision et ownership. Maintenir confiance entre parties via transparence métrique."

---

**Réponse courte**
Je transforme le conflit en arbitrage explicite risque/valeur avec options graduées, critères de mitigation et validation partagée.

**Réponse senior**
- Exposer risques avec impact business concret.
- Proposer options: full fix, mitigation temporaire, feature flag.
- Définir garde-fous et date de régularisation.
- Documenter décision et ownership.
- Maintenir confiance entre parties via transparence métrique.

**Exemple réel (e-commerce)**
Lancement promo maintenu avec périmètre réduit et monitoring renforcé pendant correction sécurité critique.

**Exemple code (implémentation)**
```java
public record TradeoffDecision(
	String option,
	String risk,
	String mitigation,
	LocalDate revisitDate
) {}

public class TradeoffBoard {
	public TradeoffDecision decideFastWithMitigation() {
		return new TradeoffDecision("partial_release", "medium", "feature_flag+monitoring", LocalDate.now().plusDays(7));
	}
}
```

**Erreurs fréquentes**
- Décider sans parties prenantes clés.
- Livrer sans mitigation mesurable.

**Relance recruteur probable**
"Comment formalises-tu ces décisions pour audit ultérieur ?"

### P2-Q100 - Simulation finale entretien senior full-stack

**Question piège**
"En 2 minutes, comment structures-tu ta réponse à une question croisée Java/Spring/Angular/Kafka ?"

### Question simple (ou définition)

**Question**
"Simulation finale entretien senior full-stack ?"

**Réponse courte**
"Je réponds en 4 temps : contexte, choix technique, trade-offs, validation. Je relie toujours la solution à un impact produit mesurable."

**Réponse senior**
"Cadrer hypothèses rapidement. Proposer architecture minimal viable robuste. Expliquer risques et mitigations. Donner métriques de succès (latence, erreur, conversion). Conclure par plan d'itération et testabilité."

---

**Réponse courte**
Je réponds en 4 temps: contexte, choix technique, trade-offs, validation. Je relie toujours la solution à un impact produit mesurable.

**Réponse senior**
- Cadrer hypothèses rapidement.
- Proposer architecture minimal viable robuste.
- Expliquer risques et mitigations.
- Donner métriques de succès (latence, erreur, conversion).
- Conclure par plan d’itération et testabilité.

**Exemple réel (e-commerce)**
Cas flash sale: Angular UX progressive, Spring résilience/idempotence, Kafka pour découplage, tests Gatling pour validation SLO.

**Exemple code (implémentation)**
```java
public class InterviewAnswerFramework {
	public String answer(String context, String choice, String tradeoff, String validation) {
		return String.join(" | ", context, choice, tradeoff, validation);
	}
}
```

**Erreurs fréquentes**
- Réponse trop technique sans lien business.
- Oublier la validation empirique (tests/métriques).

**Relance recruteur probable**
"Si tu dois simplifier ta solution de 30%, que retires-tu en premier ?"

---

## Bilan Exécution Option C
- Top 100 questions prioritaires livrées avec réponses senior, exemples réels e-commerce et snippets d’implémentation.
- Couverture équilibrée: Java/Spring/Security/WebFlux/Architecture/Tests/Angular/Kafka/TDD-DDD/System design.

### Prochaine Étape Recommandée
1. Générer une version "réponse orale 90 secondes" pour les 100 questions.
2. Générer 3 simulations d’entretien complètes (pièges, architecture, system design).
3. Générer une anti-sèche finale des 30 pièges les plus probables.
