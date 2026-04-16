1. What is Spring Boot and how is it different from Spring Framework?
Reponse: Spring Framework est le socle (IoC, AOP, MVC, Data, Security), alors que Spring Boot est une surcouche d'industrialisation. Boot reduit drastiquement le boilerplate grace a l'auto-configuration, les starters et les conventions de production (Actuator, metrics, health). En entreprise, j'utilise Spring Framework pour la flexibilite conceptuelle, et Spring Boot pour accelerer le delivery avec une architecture propre et deployable rapidement.

2. How does Spring Boot auto-configuration work internally?
Reponse: Au demarrage, Boot lit les classes declarees dans AutoConfiguration.imports et active des configurations conditionnelles via @ConditionalOnClass, @ConditionalOnMissingBean, @ConditionalOnProperty, etc. Le principe est: "configure si necessaire, ne jamais casser ce que le dev a deja defini". En pratique, je garde le controle en surchargeant les beans ou en desactivant des auto-configurations ciblées.

3. What is @SpringBootApplication?
Reponse: C'est un meta-annotation qui combine @Configuration, @EnableAutoConfiguration et @ComponentScan. Elle marque la classe de demarrage et definit le point racine de scan des composants. Bonne pratique senior: placer cette classe au niveau package racine pour eviter les scans incomplets ou excessifs.

4. Explain Spring Bean lifecycle.
Reponse: Cycle de vie standard: instanciation du bean, injection des dependances, callbacks Aware, BeanPostProcessor, @PostConstruct, bean pret a l'usage, puis @PreDestroy a l'arret. Comprendre ce cycle est critique pour eviter les effets de bord (ex: logique metier executee trop tot). Je reserve l'initialisation lourde a des hooks explicites et monitorables.

5. What is Dependency Injection in Spring?
Reponse: La DI delegue a Spring la creation et l'assemblage des objets via le conteneur IoC. Le code devient faiblement couple, testable et evolutif. Cote architecture, cela force une separation nette des responsabilites et facilite l'injection de doubles en test.

6. Constructor vs Field Injection.
Reponse: Je privilegie l'injection par constructeur: dependances immuables, explicites et testables sans reflection. Field injection cache les dependances, complexifie les tests unitaires et augmente le risque de NullPointer en dehors du conteneur. En code review senior, c'est un point de qualite non negociable.

7. What is ApplicationContext?
Reponse: ApplicationContext est le conteneur central Spring qui gere les beans, la resolution de dependances, les events, les messages i18n et certains aspects AOP/proxy. C'est plus riche que BeanFactory. En production, je l'utilise aussi pour l'observabilite via events de contexte.

8. Difference between @Component, @Service, @Repository.
Reponse: Fonctionnellement, ce sont des stereotypes de composant; semantiquement, ils documentent l'intention architecturale. @Repository ajoute la traduction d'exceptions de persistance. En equipe, cette semantique facilite les conventions, la lecture du code et l'analyse statique.

9. What is @Configuration and @Bean?
Reponse: @Configuration declare une classe de configuration explicite, et @Bean declare un objet gere par Spring. C'est ideal pour instancier des classes tierces que l'on ne peut pas annoter. Je l'utilise pour centraliser des dependances techniques (clients HTTP, ObjectMapper, strategy beans).

10. How does Spring manage singleton beans?
Reponse: Par defaut, le scope est singleton par ApplicationContext, avec une instance unique et partagee. Spring gere la creation thread-safe au demarrage, mais la thread-safety du contenu du bean reste a la charge du developpeur. Bonne pratique: bean stateless ou etat immutable.

11. What is @Autowired and how does it work?
Reponse: @Autowired demande au conteneur de resoudre une dependance par type (puis nom/qualifier en cas d'ambiguite). Avec un seul constructeur, l'annotation est meme optionnelle. En architecture mature, je combine constructeur + interfaces pour maitriser le couplage.

12. What is @Qualifier?
Reponse: @Qualifier desambiguise l'injection lorsqu'il y a plusieurs beans compatibles. Cela permet de selectionner explicitement une implementation selon un besoin metier ou technique. Je l'emploie avec des noms coherents (ex: primaryDataSource, replicaDataSource).

13. What is @Primary?
Reponse: @Primary definit le bean par defaut en cas de conflit de type. Cela reduit le bruit de configuration mais doit rester explicite dans les zones critiques. Je combine souvent @Primary pour le chemin nominal et @Qualifier pour les exceptions.

14. Explain @Profile.
Reponse: @Profile active des beans selon l'environnement (dev, test, staging, prod). C'est un mecanisme cle pour separer les strategies d'infrastructure sans if/else dans le code. Je l'utilise avec prudence pour eviter la derive "ca marche en dev mais pas en prod".

15. What is Spring Boot Starter?
Reponse: Un starter est un meta-package de dependances coherentes pour un cas d'usage (web, data-jpa, security...). Il garantit une stack compatible et accelere le setup projet. Je prefere des starters ciblés pour maitriser l'empreinte et le temps de demarrage.

16. What is Spring Boot Actuator?
Reponse: Actuator expose des endpoints d'operations et d'observabilite (health, metrics, info, env, prometheus...). C'est indispensable pour superviser une application en prod. Je l'intègre systematiquement avec des politiques de securite strictes.

17. How to expose health and metrics endpoints?
Reponse: On configure management.endpoints.web.exposure.include (ex: health, metrics, prometheus) et management.endpoint.health.show-details selon l'environnement. Les endpoints sensibles sont proteges par Spring Security et des reseaux internes. Cote SRE, je couple cela a des alertes actionnables.

18. What is Spring Boot DevTools?
Reponse: DevTools apporte le redemarrage automatique, le LiveReload et des defaults de dev pour accelerer les iterations locales. Il ne doit pas etre embarque en production. Je l'utilise pour raccourcir la boucle feedback sans impacter le runtime final.

19. What is Spring Boot CLI?
Reponse: Spring Boot CLI permet d'executer rapidement des scripts/apps Spring (souvent en Groovy) pour prototyper. En contexte pro, je l'utilise rarement en prod mais il reste utile pour des POC ou des demos techniques rapides.

20. What is Embedded Tomcat?
Reponse: Tomcat embarque signifie que le serveur HTTP est inclus dans le jar executable. On deploie l'application comme un artefact autonome, sans serveur d'app externe. Cela simplifie CI/CD, rollback et portabilite cloud.

21. How to change default port in Spring Boot?
Reponse: Via server.port dans application.yml/properties, via variable d'environnement (SERVER_PORT) ou argument runtime. En production, je privilegie l'override externe pour respecter le principe immutable artifact + mutable config.

22. How to externalize configuration?
Reponse: Spring Boot supporte une hierarchie de sources: fichiers, variables d'env, arguments, Config Server, secrets manager. Je separe strictement config applicative et secrets, avec rotation des credentials et audit d'acces.

23. application.yml vs application.properties
Reponse: Les deux sont equivalents fonctionnellement. YAML est plus lisible pour des structures imbriquees, properties est plus simple et explicite pour petits fichiers. En equipe, le choix doit etre standardise pour eviter la fragmentation.

24. How to use @Value annotation?
Reponse: @Value injecte une propriete ponctuelle (ex: timeout, endpoint). C'est pratique mais limite pour des configurations complexes. En senior, je reserve @Value aux cas simples et prefere @ConfigurationProperties pour la robustesse.

25. What is @ConfigurationProperties?
Reponse: Cette annotation mappe un prefixe de config vers un objet type-safe, validable et maintenable. Elle facilite la documentation et evite les chaines magiques dispersées. Je la combine souvent avec validation JSR-380 pour fail-fast au boot.

26. Spring Boot logging mechanism
Reponse: Boot configure par defaut SLF4J avec Logback et adapte le niveau selon profils/environnements. L'important est de penser logs structures, correlation IDs et hygiene de volumetrie. Un bon logging sert autant au debug qu'a la preuve operationnelle.

27. How to change logging level?
Reponse: Via logging.level.<package>=DEBUG/INFO..., dans la config ou dynamiquement via Actuator loggers endpoint. En production, je monte temporairement le niveau sur un scope limite pour reduire le bruit et le cout.

28. What is Logback?
Reponse: Logback est l'implementation de logging par defaut dans Spring Boot. Elle permet rolling policies, appenders multiples et encodage JSON via extensions. Je l'utilise avec une convention de logs orientee observabilite distribuee.

29. What is Spring AOP?
Reponse: AOP permet de factoriser les concerns transverses (log, transaction, securite, audit) hors du code metier. On applique des advices autour de join points via proxies. C'est puissant, mais je limite son usage aux cas lisibles et testables.

30. What is @Aspect?
Reponse: @Aspect declare une classe d'aspects contenant des pointcuts et advices (@Before, @After, @Around...). L'enjeu senior est de garder des pointcuts precis pour eviter des effets globaux non voulus. Je documente toujours clairement la portee.

31. Explain @Transactional
Reponse: @Transactional delimite une frontiere transactionnelle: commit si succes, rollback selon regles d'exception. L'annotation agit via proxy, donc attention aux appels internes de methode. Je place les transactions au niveau service, pas controller.

32. Transaction propagation
Reponse: La propagation definit comment une methode se comporte vis-a-vis d'une transaction existante (REQUIRED, REQUIRES_NEW, MANDATORY...). Le choix impacte coherence, performance et isolation metier. En pratique, REQUIRED pour le nominal, REQUIRES_NEW pour des blocs techniques isoles (audit, outbox).

33. Isolation levels
Reponse: Les niveaux READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, SERIALIZABLE gerent les anomalies de concurrence. Plus l'isolation est forte, plus le cout peut augmenter. Je choisis selon SLA metier et comportement reel du SGBD cible.

34. rollbackFor
Reponse: Par defaut, Spring rollback sur RuntimeException/Error. rollbackFor permet d'etendre a des exceptions checked. Je l'utilise quand la semantique metier impose un rollback explicite et traceable.

35. JPA vs Hibernate
Reponse: JPA est la specification; Hibernate est une implementation majeure de cette specification. Concevoir contre l'API JPA preserve la portabilite, tout en exploitant des optimisations Hibernate quand necessaire. Le bon equilibre est architecture d'abord, tuning ensuite.

36. Spring Data JPA
Reponse: Spring Data JPA reduit le code DAO en generant des repositories a partir d'interfaces et conventions de nommage. Productivite elevee, mais il faut maitriser les requetes generees pour eviter les surprises SQL. Je valide toujours avec logs SQL et tests de charge.

37. JpaRepository
Reponse: JpaRepository fournit CRUD, pagination, tri et batch operations prêtes a l'emploi. C'est excellent pour le nominal, mais les cas complexes doivent basculer vers @Query/specifications/custom repository. Un senior sait quand sortir de l'abstraction.

38. EntityManager
Reponse: EntityManager pilote le contexte de persistance (attach, detach, flush, clear, merge). Il donne le controle fin sur le cycle des entites et les requetes JPQL/criteria natives. Je l'utilise pour les scenarios de performance ou logique transactionnelle avancee.

39. Lazy vs Eager loading
Reponse: Lazy charge a la demande, Eager charge immediatement. Eager peut provoquer surcharge memoire et jointures inutiles; Lazy peut exposer des LazyInitializationException hors transaction. Bonne pratique: Lazy par defaut + fetch explicite selon cas d'usage.

40. N+1 problem
Reponse: N+1 survient quand une requete initiale declenche N requetes supplementaires pour les relations. Cela degrade fortement la latence en prod. Solutions: fetch join, entity graph, projections, batch fetching et revue des acces ORM.

41. JPA performance tuning
Reponse: Les leviers clés sont la maitrise du SQL emis, la reduction des select inutiles, le batch write, l'indexation et la pagination correcte. Je mesure toujours avant/apres (APM + DB metrics) pour eviter les optimisations intuitives non prouvees.

42. Caching
Reponse: Le cache reduit la latence et la charge backend sur les lectures frequentes. Il faut definir une strategie d'invalidation claire, sinon on echange performance contre incoherence fonctionnelle. Je pense cache comme un composant metier, pas juste technique.

43. @Cacheable vs @CacheEvict
Reponse: @Cacheable stocke le resultat d'une methode pour des cles donnees; @CacheEvict invalide des entrees (ou tout le cache). En pratique, je les combine avec des regles de TTL et d'invalidation sur ecritures pour la coherence.

44. Redis integration
Reponse: Redis s'integre via Spring Data Redis pour cache, sessions, locks distribues ou pub/sub. C'est tres efficace, mais il faut maitriser serialisation, expiration et gestion memoire. En prod, j'ajoute supervision de hit ratio et eviction.

45. REST basics
Reponse: REST repose sur des ressources identifiees par URI, des verbes HTTP semantiques, des representations stateless et des codes de statut explicites. Une API REST mature est previsible, versionnee et documentee. Je privilegie la compatibilite backward et les contrats stables.

46. @RestController
Reponse: @RestController combine @Controller + @ResponseBody et serialise directement les retours en JSON/XML. C'est l'annotation standard pour API backend modernes. J'y associe validation d'entree, DTO explicites et gestion d'erreurs centralisee.

47. @RequestMapping vs @GetMapping
Reponse: @RequestMapping est generique (toutes methodes HTTP), alors que @GetMapping est specialise et plus lisible. Je favorise les annotations specialisees pour clarifier l'intention et reduire les ambiguïtés d'endpoint.

48. ResponseEntity
Reponse: ResponseEntity permet de controler status, headers et body de facon fine. C'est ideal pour exprimer clairement les cas 200/201/204/400/404/409... En API publique, je l'utilise pour standardiser les reponses et enrichir les headers utiles.

49. @PathVariable
Reponse: @PathVariable mappe un segment d'URL vers un parametre de methode, souvent pour l'identifiant de ressource. Cela renforce la lisibilite REST et l'alignement avec les conventions HTTP. Je valide format et existence rapidement pour limiter les erreurs en aval.

50. @RequestParam
Reponse: @RequestParam recupere des parametres de requete (filtre, tri, pagination, flags). Je l'utilise avec valeurs par defaut et validation pour maintenir des endpoints robustes. C'est cle pour les APIs de recherche.

51. @RequestBody
Reponse: @RequestBody deserialise le payload JSON/XML vers un DTO Java. Je combine toujours avec @Valid et des contraintes metier explicites pour un fail-fast propre. Cela protege le domaine contre des donnees invalidees tardivement.

52. @ControllerAdvice
Reponse: @ControllerAdvice centralise des concerns transverses web, surtout la gestion globale des exceptions. Cela evite la duplication de try/catch dans les controllers. En senior, je standardise un format d'erreur unique pour toute l'API.

53. REST exception handling
Reponse: La gestion d'erreurs REST doit etre coherente, stable et actionnable (code, message, details, correlationId). Je mappe les exceptions techniques vers des codes metiers appropries et j'evite d'exposer des details sensibles.

54. HATEOAS
Reponse: HATEOAS ajoute des liens dans les representations pour guider dynamiquement la navigation client. C'est utile pour des APIs evolutives ou orientees workflow. Je l'applique seulement quand la valeur fonctionnelle est claire, pas par dogme.

55. Pagination & Sorting
Reponse: Pagination et tri evitent les reponses massives et ameliorent performance/UX. Avec Spring Data, Page/Sort simplifient l'implementation. En gros volumes, je prefere parfois keyset pagination pour des perfs plus stables.

56. Spring Security
Reponse: Spring Security fournit un cadre complet pour authentification, autorisation, protection CSRF, gestion session/token et chaines de filtres. C'est puissant mais exige une configuration explicite et testee. Je securise par defaut, puis j'ouvre strictement le necessaire.

57. Authentication flow
Reponse: Le flux classique: extraction des credentials/token, delegation a AuthenticationManager, chargement des droits, creation du SecurityContext. En JWT stateless, chaque requete reconstruit le contexte a partir du token verifie.

58. JWT
Reponse: JWT transporte des claims signes, permettant une auth stateless scalable. Points critiques: duree de vie courte, rotation de cle, revocation strategy, verification stricte signature/issuer/audience. Je ne mets jamais de donnees sensibles en clair dans le token.

59. OAuth2
Reponse: OAuth2 delegue l'authentification/autorisation a un fournisseur d'identite (Auth Server). Selon le contexte, j'utilise Authorization Code + PKCE pour les clients publics et Client Credentials pour service-to-service. La gouvernance des scopes est essentielle.

60. CORS
Reponse: CORS controle quels domaines peuvent appeler l'API depuis un navigateur. Je configure des origines explicites, jamais '*' en prod avec credentials. C'est un sujet de securite front/back, pas juste un detail de config.

61. Securing REST APIs
Reponse: Je combine TLS, auth forte, validation stricte des inputs, controle d'acces par role/scope, rate limiting et journaux d'audit. J'ajoute des tests de securite automatiques et une revue des dependances (CVE). La securite est un processus continu.

62. Filter vs Interceptor
Reponse: Un Filter agit au niveau servlet (avant Spring MVC), utile pour concerns bas niveau (trace, CORS, security pre-processing). Un Interceptor agit sur les handlers Spring MVC, plus proche de la logique web applicative. Le choix depend du niveau ou l'on veut intervenir.

63. Spring Cloud
Reponse: Spring Cloud apporte des briques pour microservices distribues: config centralisee, discovery, gateway, resilience, tracing. Je l'emploie quand la complexite distribuee est justifiee, sinon je garde un monolithe modulaire plus simple.

64. Eureka
Reponse: Eureka est un registre de services pour discovery dynamique. Les instances s'enregistrent et les clients resolvent les cibles sans hardcoding d'IP. En pratique moderne, on l'utilise moins avec Kubernetes qui fournit deja service discovery.

65. API Gateway
Reponse: La gateway centralise routage, auth, quotas, transformation et observabilite en entree du SI. Elle decharge les microservices de concerns transverses et uniformise les policies. Je surveille sa latence car elle est critique dans la chaine.

66. Config Server
Reponse: Config Server centralise la configuration externe des services (souvent via Git + chiffrement). Il facilite la coherence entre environnements et les changements sans rebuild. Je verrouille l'acces et versionne strictement les changements de config.

67. Feign Client
Reponse: Feign permet de declarer des clients HTTP via interfaces annotées, lisibles et maintenables. Avec Spring Cloud OpenFeign, on integre facilement retries/timeouts/interceptors. J'ajoute toujours des politiques de resilience autour des appels reseau.

68. Ribbon
Reponse: Ribbon etait un client-side load balancer historique de Netflix, maintenant deprecie dans l'ecosysteme Spring Cloud recent. On privilegie Spring Cloud LoadBalancer. Important en entretien: connaitre l'historique et les remplacements actuels.

69. Circuit Breaker
Reponse: Le circuit breaker evite l'effondrement en cascade quand une dependance devient instable. Il ouvre le circuit apres seuil d'erreurs, puis teste une reprise progressive. C'est un pilier de resilience en architecture distribuee.

70. Resilience4j
Reponse: Resilience4j offre circuit breaker, retry, bulkhead, rate limiter, time limiter avec integration Spring Boot. Je configure des seuils bases sur des mesures reelles, pas arbitraires. L'objectif est de proteger le systeme sans degrader inutilement le service.

71. Retry Pattern
Reponse: Le retry traite les erreurs transitoires (reseau, timeout ponctuel) avec backoff exponentiel et jitter. Sans garde-fous, il peut aggraver la saturation. Je l'applique seulement sur des operations idempotentes et bornees.

72. Rate Limiting
Reponse: Le rate limiting protege l'API contre abus et pics, et garantit l'equite entre consommateurs. Strategies courantes: token bucket, leaky bucket, sliding window. Je definis des quotas par client/plan avec telemetry et retours HTTP 429 clairs.

73. Distributed Tracing
Reponse: Le tracing distribue suit une requete a travers plusieurs services via trace/span IDs. Il reduit enormement le MTTR sur incidents complexes. J'exige la propagation de contexte dans HTTP, messaging et traitements async.

74. Zipkin
Reponse: Zipkin collecte et visualise les traces distribuees pour analyser latences et dependances. C'est utile pour detecter les hotspots et ruptures de propagation. Je l'integre avec sampling ajuste pour equilibrer cout et visibilite.

75. Sleuth
Reponse: Spring Cloud Sleuth (historique) ajoutait automatiquement trace/span IDs dans logs et appels sortants. Aujourd'hui, Micrometer Tracing prend le relais dans l'ecosysteme recent. En entretien, mentionner cette evolution montre une veille technique active.

76. Kafka integration
Reponse: Avec Spring for Apache Kafka, on implemente producers/consumers robustes avec gestion offsets, retries et DLQ. Je pense toujours schema evolution, idempotence et ordre des messages. En prod, les metrics de lag sont critiques.

77. Event-driven architecture
Reponse: L'architecture event-driven decouple producteurs et consommateurs pour gagner en scalabilite et resilience. Elle impose une discipline de contrats d'evenements, observabilite et gestion de coherence eventual consistency. Je recommande l'outbox pattern pour fiabiliser la publication.

78. Async processing
Reponse: Le traitement asynchrone decouple la reponse utilisateur des taches longues (emails, enrichissements, calculs). Il ameliore la reactivite percue et la capacite globale. Mais il exige supervision, retries et gestion stricte des erreurs.

79. @Async
Reponse: @Async execute une methode sur un executor dedie. Je configure explicitement les pools (taille, queue, rejection policy) pour eviter les saturations silencieuses. Je n'utilise jamais les defaults sans analyse de charge.

80. CompletableFuture
Reponse: CompletableFuture permet de composer des taches async (thenCompose, allOf, exception handling) de facon declarative. C'est tres puissant pour orchestrer des appels paralleles. Je fais attention a la gestion des timeouts et du contexte de securite/tracing.

81. WebClient
Reponse: WebClient est le client HTTP moderne de Spring (reactif, non bloquant, performant sous charge). Il supporte filtres, timeouts, retries et backpressure. Je le prefere pour les nouveaux developpements, meme en mode bloquant via block dans cas limites.

82. RestTemplate vs WebClient
Reponse: RestTemplate est mature mais en maintenance, WebClient est l'avenir recommande. WebClient est plus flexible pour le streaming/reactif et l'observabilite moderne. En migration, je cible d'abord les points de contention reseau.

83. Reactive Programming
Reponse: Le reactif traite des flux asynchrones non bloquants avec backpressure, utile pour I/O intensif a haute concurrence. Ce n'est pas une solution universelle: plus complexe a debugger et raisonner. Je le choisis quand le profil de charge le justifie clairement.

84. Mono & Flux
Reponse: Mono represente 0..1 element, Flux represente 0..N elements. Ce sont les types de base Reactor pour composer pipelines reactifs avec transformations, erreurs et controle du flux. La maitrise des operators est essentielle pour eviter des comportements inattendus.

85. Spring WebFlux
Reponse: WebFlux est la stack web reactive de Spring (Netty/Tomcat adaptif), orientee non bloquant. Elle convient bien aux APIs I/O-bound et streaming. Je garde une architecture coherente: eviter de melanger reactif et blocant sans isolation.

86. Docker with Spring Boot
Reponse: Je package l'app en image legere, non-root, avec couches optimisees (layertools/buildpacks) et healthchecks. Le but est un demarrage rapide, une surface d'attaque reduite et des deploiements reproductibles. Je versionne strictement image et base image.

87. Kubernetes deployment
Reponse: Sur Kubernetes, je definis Deployments, Services, ConfigMaps/Secrets, probes et ressources CPU/RAM. Je calibre requests/limits selon metriques reelles pour stabilite et cout. Les rolling updates + autoscaling completent la strategie de prod.

88. CI/CD pipeline
Reponse: Un pipeline senior inclut build, tests unitaires/integration, analyse statique, scan securite, packaging, deploiement progressif et rollback automatise. L'objectif est un lead time court avec haut niveau de confiance. Chaque etape doit etre traceable et observable.

89. Blue-Green Deployment
Reponse: Blue-Green maintient deux environnements identiques; on bascule le trafic du bleu vers le vert apres validation. Avantage majeur: rollback quasi instantane. Cout: duplication temporaire d'infrastructure.

90. Canary Deployment
Reponse: Canary expose progressivement une nouvelle version a un faible pourcentage d'utilisateurs, puis monte en charge si les indicateurs restent sains. C'est ideal pour reduire le risque produit. Je pilote avec SLOs, alertes et criteres de promotion explicites.

91. Centralized logging
Reponse: La centralisation des logs permet recherche transverse, audit et correlation multi-services. Sans cela, diagnostiquer un incident distribue devient lent et incertain. Je standardise format JSON, champs communs et retention gouvernee.

92. ELK Stack
Reponse: ELK (Elasticsearch, Logstash, Kibana) collecte, indexe et visualise les logs a grande echelle. Je complete souvent avec Beats/Fluent Bit pour ingestion. En prod, je gere index lifecycle policy pour maitriser cout et performance.

93. Monitoring
Reponse: Le monitoring combine metrics, logs, traces et alerting centré SLO/SLI. La valeur n'est pas de "tout monitorer" mais de monitorer ce qui predit une degradation utilisateur. Je distingue clairement signaux de symptome et causes racines.

94. Micrometer
Reponse: Micrometer est la facade de metrics de Spring Boot vers Prometheus, Datadog, etc. Il permet d'instrumenter proprement compteurs, timers, gauges. Je soigne la cardinalite des labels pour eviter l'explosion des series temporelles.

95. Health checks
Reponse: Les health checks doivent differencier liveness (processus vivant) et readiness (service pret a recevoir du trafic). Je garde des checks rapides, fiables, et non destructifs. Une mauvaise readiness peut provoquer des boucles de redemarrage inutiles.

96. Graceful shutdown
Reponse: Le graceful shutdown stoppe l'acceptation de nouvelles requetes puis laisse finir les requetes en cours dans un delai borne. Cela reduit erreurs client lors des deploiements. Je l'aligne avec timeouts LB, Kubernetes et clients.

97. Load balancing
Reponse: Le load balancing repartit la charge entre instances pour resilence et performance. On combine souvent L4/L7 et des strategies (round-robin, least-connections, weighted). Je base le dimensionnement sur telemetry reelle, pas sur suppositions.

98. Handling high traffic
Reponse: Pour haut trafic: scale horizontal, cache multi-niveaux, asynchronisme, protection amont (rate limit), optimisation DB et tests de charge reguliers. J'etablis des budgets de latence par couche pour guider les optimisations priorisees.

99. Designing scalable microservices
Reponse: Un microservice scalable commence par des frontieres de domaine claires, des contrats stables, une base de donnees par service et une forte observabilite. Je privilegie l'autonomie d'equipe, la resilience et l'automatisation deploiement/test. La scalabilite est autant organisationnelle que technique.

100. Troubleshooting production issues
Reponse: Ma methode: qualifier l'impact, stabiliser (mitigation), collecter faits (metrics/logs/traces), identifier cause racine, corriger, puis prevenir recurrence via tests/alertes/postmortem. Je priorise toujours la restauration de service avant l'elegance technique. L'efficacite en incident repose sur preparation et discipline.