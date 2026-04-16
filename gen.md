1. What is Clean Code and why does it matter in large systems?
Reponse: Le Clean Code, c'est du code lisible, maintenable et explicite sur l'intention metier. Dans les grands systemes, la majorite du cout est en maintenance, pas en creation initiale. Un code propre reduit les regressions, accelere l'onboarding et diminue fortement le time-to-fix en production.

2. What are the main principles of Clean Code?
Reponse: Les principes cle sont lisibilite, simplicite, responsabilites claires, faible couplage, nommage explicite, gestion d'erreurs coherente et tests robustes. En pratique, je vise du code que l'equipe peut comprendre sans contexte oral. Le meilleur indicateur: un changement local reste local.

3. What makes a method “clean”?
Reponse: Une methode propre fait une seule chose, avec un nom precis, peu de branches, peu d'arguments et une logique lineaire. Elle expose l'intention, pas les details techniques inutiles. Si je dois scroller longtemps pour comprendre, elle n'est pas propre.

4. How do you choose meaningful variable and method names?
Reponse: Je nomme selon le vocabulaire metier (ubiquitous language), pas selon l'implementation. Un nom doit repondre a "quoi" et "pourquoi" sans commentaire supplementaire. J'evite abbreviations ambiguës, prefixes techniques et noms trop generiques.

5. What is the ideal size of a function?
Reponse: Il n'y a pas de nombre magique, mais une fonction devrait tenir dans une fenetre mentale courte. Generalement, 10-20 lignes bien structurees suffisent pour la plupart des cas. Je prefère decouper par intention plutot que par taille arbitraire.

6. What is code smell? Give real examples.
Reponse: Un code smell est un signal de dette de conception, pas un bug direct. Exemples reels: methodes de 300 lignes, classes "god object", duplication massive, bool flags qui multiplient les branches, chaines if/else metier partout. Ce sont des accelerateurs de regressions.

7. How do you refactor legacy code safely?
Reponse: Je commence par figer le comportement avec tests characterization, puis je refactor par petits pas atomiques. Chaque etape doit rester deployable et reversible. Je m'appuie sur CI + revues + feature flags si le risque est produit.

8. What is the Single Responsibility Principle (SRP)?
Reponse: Une classe/module doit avoir une seule raison de changer. Cela ne veut pas dire "une methode", mais une responsabilite fonctionnelle coherente. SRP reduit les effets de bord quand un besoin evolue.

9. What is the Open/Closed Principle (OCP)?
Reponse: Les composants doivent etre ouverts a l'extension et fermes a la modification. On ajoute du comportement via polymorphisme/composition sans casser le code stable. En entreprise, c'est cle pour evoluer vite sans regressions massives.

10. What is the Liskov Substitution Principle (LSP)?
Reponse: Un sous-type doit pouvoir remplacer son type de base sans changer le comportement attendu. Si une sous-classe viole les invariants ou jette des exceptions inattendues, LSP est casse. C'est un principe de confiance contractuelle.

11. What is the Interface Segregation Principle (ISP)?
Reponse: Mieux vaut plusieurs interfaces fines qu'une grosse interface qui force des dependances inutiles. Cela evite les implementations vides et le couplage artificiel. ISP rend les contrats plus clairs et testables.

12. What is the Dependency Inversion Principle (DIP)?
Reponse: Les couches haut niveau ne dependent pas des details, elles dependent d'abstractions. Les details implementent ces abstractions. DIP facilite testabilite, modularite et remplacement d'infrastructure sans toucher au coeur metier.

13. How do you apply SOLID in a Spring Boot project?
Reponse: Je separe controller/service/domain/repository, j'injecte via interfaces, je limite les services "orchestres" trop gros, et je garde les entites focalisees metier. Les adapters techniques (DB, messaging, HTTP) restent en bordure. On teste le domaine independamment de Spring.

14. When can SOLID principles be overkill?
Reponse: Sur un petit service temporaire ou un POC, appliquer toute la ceremonie SOLID peut ralentir sans ROI. Le piege est l'abstraction prematuree. Je cherche le bon niveau de design pour la complexite reelle, pas pour une complexite hypothétique.

15. What is the KISS principle?
Reponse: KISS (Keep It Simple, Stupid) dit qu'une solution simple et lisible est preferable a une solution brillante mais fragile. La simplicite reduit les bugs et accelere la maintenance. En prod, la robustesse bat l'elegance theorique.

16. What is the DRY principle?
Reponse: DRY (Don't Repeat Yourself) vise a eviter la duplication de connaissance metier. Dupliquer une logique critique multiplie les incoherences futures. Attention: DRY concerne la connaissance, pas chaque ligne similaire.

17. Difference between DRY and over-engineering.
Reponse: DRY supprime les duplications utiles apres observation; l'over-engineering abstrait trop tot "au cas ou". Le premier simplifie, le second complique. Je commence simple, puis j'extrais quand un pattern stable emerge.

18. What is YAGNI and when to apply it?
Reponse: YAGNI (You Aren't Gonna Need It) rappelle de ne pas coder des besoins non demandes. Je l'applique fortement en backlog mouvant et contexte produit incertain. On optimise pour la livraison de valeur, pas pour des scenarios imaginaires.

19. What is coupling and cohesion?
Reponse: Le couplage mesure la dependance entre modules; la cohesion mesure l'unite interne d'un module. Bon design: faible couplage, forte cohesion. Cela rend le systeme evolutif et limite l'effet domino.

20. How to reduce tight coupling in a system?
Reponse: J'introduis des interfaces stables, des evenements/domain events, de l'injection de dependances et des contrats explicites. Je reduis aussi les dependances transverses implicites (singletons globaux, appels directs partout). L'objectif est l'autonomie des composants.

21. What is layered architecture?
Reponse: Architecture en couches (presentation, application, domaine, infrastructure) avec responsabilites separées. Elle clarifie les flux et simplifie la gouvernance technique. Son risque: devenir trop ceremonieuse si mal adaptee au contexte.

22. What is hexagonal architecture (ports & adapters)?
Reponse: L'hexagonale place le domaine au centre et connecte le monde externe via ports (contrats) et adapters (implementations). On inverse les dependances: le metier ne connait ni DB ni framework. C'est excellent pour testabilite et resilience au changement technique.

23. Difference between hexagonal, clean, and onion architecture.
Reponse: Les trois partagent la meme idee: domaine central, dependances vers l'interieur. Hexagonal insiste sur ports/adapters, Onion sur couches concentriques, Clean sur separation use cases/interfaces. En pratique, ce sont des variantes compatibles.

24. What is separation of concerns?
Reponse: C'est la separation des responsabilites pour que chaque composant traite un probleme precis. Cela simplifie comprehension, tests et evolutions independantes. Le melange des concerns est une source majeure de dette technique.

25. What is domain-driven design (DDD)?
Reponse: DDD est une approche de modelisation orientee metier pour gerer la complexite. Elle aligne code et langage business via modeles explicites, bounded contexts et regles metier bien encapsulees. C'est autant une pratique d'equipe qu'une technique de code.

26. What is a bounded context?
Reponse: Un bounded context delimite un perimetre ou un modele et un vocabulaire ont un sens precis. Le meme terme peut avoir un autre sens dans un autre contexte. C'est fondamental pour eviter les modeles "universels" ingérables.

27. What is an aggregate in DDD?
Reponse: Un aggregate regroupe des objets metier autour d'une aggregate root qui garantit les invariants transactionnels. Les modifications passent par la racine. Cela protege la coherence et clarifie les frontieres de transaction.

28. What is an entity vs value object?
Reponse: Une entity a une identite stable dans le temps; un value object est defini par sa valeur, souvent immutable. Les value objects simplifient egalite, testabilite et robustesse. Savoir distinguer les deux evite beaucoup d'erreurs de modelisation.

29. What is a domain service?
Reponse: Un domain service porte une logique metier qui ne "vit" naturellement dans aucune entity/value object. Il reste pur metier, sans details techniques. C'est utile pour des regles transverses a plusieurs aggregates.

30. What is a repository in DDD?
Reponse: Le repository est une abstraction de persistance pour charger/sauver des aggregates. Il appartient au domaine comme contrat, son implementation est infrastructure. Cela protege le metier des details ORM/SQL.

31. What is ubiquitous language?
Reponse: C'est le langage commun entre experts metier et developpeurs, reflechi dans le code. Quand noms et conversations sont alignes, les ambiguïtés chutent. C'est un accelerateur de qualite produit.

32. What is event storming?
Reponse: Atelier collaboratif qui cartographie evenements metier, commandes, acteurs et zones de friction. Il permet d'identifier rapidement bounded contexts et flux critiques. Excellent outil de cadrage avant implementation.

33. What are domain events?
Reponse: Ce sont des faits metier deja arrives (ex: OrderPaid) utiles pour decoupler reactions entre composants. Ils doivent etre nommes au passé et representer une verite metier. Je les utilise avec idempotence et observabilite.

34. When should you use CQRS?
Reponse: CQRS est pertinent quand modeles de lecture et ecriture divergent fortement, avec gros besoins de lecture/latence ou complexite metier elevee. Sinon, le cout peut depasser le benefice. Je l'introduis seulement avec un probleme concret a resoudre.

35. Pros and cons of CQRS.
Reponse: Avantages: scalabilite lecture, modeles optimises par usage, separation claire des responsabilites. Inconvenients: complexite operationnelle, coherence eventuale, debugging plus difficile. Il faut une equipe mature en distribue.

36. What is event sourcing?
Reponse: Event sourcing persiste la sequence d'evenements plutot que l'etat final. L'etat est reconstruit par replay, ce qui offre audit complet et temporalite metier. C'est puissant mais couteux en complexite versioning et operations.

37. When NOT to use DDD?
Reponse: Je n'utilise pas DDD complet pour CRUD simples, petits outils internes stables ou equipes sans acces aux experts metier. Dans ces cas, une architecture plus legere est plus efficace.

38. How to structure a microservice using DDD?
Reponse: Je pars d'un bounded context, puis couches claires: API/application, domaine (aggregates, services, events), infrastructure (DB, messaging, clients externes). Le service possede ses donnees et ses regles metier, avec contrats explicites vers l'exterieur.

39. What is anti-corruption layer?
Reponse: ACL est une couche de traduction qui protege le modele interne d'un modele externe legacy/incompatible. Elle evite de contaminer le domaine avec des concepts etrangers. C'est crucial dans les integrations progressives.

40. What is a shared kernel?
Reponse: Un shared kernel est une petite partie de modele partagee entre contexts proches. Il impose gouvernance forte car chaque changement impacte plusieurs equipes. Je le garde minimal pour limiter le couplage inter-contextes.

41. What is unit testing?
Reponse: Le test unitaire verifie une unite de code en isolation, rapidement et de facon deterministe. Il valide la logique locale sans dependances externes reelles. C'est la base de la confiance developpeur.

42. What makes a good unit test?
Reponse: Un bon test est lisible, stable, rapide et centre sur un comportement observable. Il suit souvent Arrange/Act/Assert et a un nom explicite. Il echoue pour la bonne raison.

43. What is test isolation?
Reponse: L'isolation garantit qu'un test n'est pas influence par l'etat d'autres tests, de l'heure systeme ou du reseau. Elle est indispensable pour eviter tests flakys et faux positifs.

44. What is mocking?
Reponse: Le mocking remplace une dependance par un double controle pour simuler comportements et verifier interactions. C'est utile quand la dependance est lente, non deterministe ou externe.

45. What is the difference between mock and stub?
Reponse: Un stub fournit des reponses predefinies; un mock verifie aussi les interactions (qui a ete appele, combien de fois, avec quels arguments). Je privilegie stubs/fakes d'abord, mocks pour interactions critiques.

46. What is Mockito and how does it work?
Reponse: Mockito est un framework Java de test doubles qui cree mocks/spies dynamiquement. Il permet de stubbing des retours et de verifier les appels via API fluide. Bien utilise, il rend les tests expressifs sans lourdeur.

47. What is @Mock vs @InjectMocks?
Reponse: @Mock cree un double controle. @InjectMocks instancie la classe testee et y injecte les mocks correspondants. Cela reduit boilerplate et clarifie le setup de test.

48. What is @Spy in Mockito?
Reponse: @Spy cree un partiel: comportement reel par defaut, mais certaines methodes peuvent etre stubbées/verifiees. C'est utile pour envelopper un objet reel sans perdre le controle de certains points.

49. When should you use spies?
Reponse: Avec moderation, quand on veut tester une classe legacy difficile a isoler ou verifier un comportement partiel. Les spies peuvent masquer un design trop couple, donc je les considere un outil transitoire.

50. What is verification in Mockito?
Reponse: verification confirme qu'une interaction attendue a eu lieu (times, never, order, arguments). C'est pertinent pour des side effects et orchestration. Je n'en abuse pas pour ne pas coupler les tests a l'implementation interne.

51. What is argument captor?
Reponse: ArgumentCaptor capture les arguments passes a une methode pour assertions detaillees. Pratique pour verifier objets construits en interne avant envoi vers un collaborateur.

52. What is JUnit and its role?
Reponse: JUnit est le framework standard de tests en Java pour executer, organiser et rapporter les tests. Il structure la suite de tests et s'integre naturellement aux pipelines CI.

53. JUnit 4 vs JUnit 5 differences.
Reponse: JUnit 5 (Jupiter) apporte architecture modulaire, extensions plus puissantes, tests parametrés modernes, meilleur support IDE/build tools. JUnit 4 repose sur runners/rules plus limites.

54. What is @BeforeEach and @AfterEach?
Reponse: Ce sont des hooks de setup/teardown executes avant/apres chaque test. Ils garantissent un contexte propre et reproductible. Je garde ces hooks minimalistes pour lisibilite.

55. What is parameterized testing?
Reponse: Permet d'executer le meme test avec plusieurs jeux de donnees. Cela augmente couverture des cas sans duplication de code test. Tres utile pour regles metier a nombreuses variations.

56. What is test coverage?
Reponse: La couverture mesure la part de code executee par les tests (lignes, branches, conditions). C'est un indicateur de risque, pas une preuve de qualite.

57. Is 100% test coverage useful?
Reponse: 100% peut donner un faux sentiment de securite si les assertions sont faibles. Je prefere couverture ciblee des chemins critiques et tests de qualite. La pertinence bat le pourcentage.

58. What is flaky test?
Reponse: Test instable qui passe ou echoue aleatoirement sans changement fonctionnel. Causes frequentes: timing, concurrence, dependances externes, ordre d'execution. Les flakys detruisent la confiance dans la CI.

59. How to write maintainable tests?
Reponse: Je privilegie des fixtures explicites, helpers sobres, assertions claires et langage metier dans les noms. Un test doit etre facile a lire 6 mois plus tard par quelqu'un d'autre.

60. What is test pyramid?
Reponse: Beaucoup de tests unitaires, moins d'integration, tres peu d'E2E. Cette pyramide optimise vitesse, cout et fiabilite du feedback. Je l'adapte selon criticite metier et contraintes techniques.

61. What is integration testing?
Reponse: Test d'integration verifie la collaboration entre composants reels (DB, messaging, web layer). Il detecte les problemes de configuration et de contrat que l'unitaire ne voit pas.

62. Difference between unit and integration tests.
Reponse: Unitaire = rapide, isole, logique locale. Integration = plus lent, contexte reel, validation des interactions systeme. Les deux sont complementaires.

63. What is @SpringBootTest?
Reponse: Annotation qui charge un contexte Spring complet pour tests d'integration applicatifs. Puissant mais couteux en temps. Je l'utilise pour scenarii traversants, pas pour chaque classe.

64. What is Testcontainers?
Reponse: Bibliotheque qui lance des dependances reelles (Postgres, Kafka, Redis...) en conteneurs pour les tests. Elle rapproche les tests de la production et reduit les faux positifs lies aux mocks.

65. How to test database interactions?
Reponse: Je combine @DataJpaTest, migrations schema, jeux de donnees realistes et assertions SQL/metier. Pour confiance maximale, j'utilise la meme famille de SGBD que la prod via Testcontainers.

66. What is end-to-end testing?
Reponse: Les E2E testent le systeme complet du point de vue utilisateur. Ils valident les parcours critiques de bout en bout. Ils sont lents et fragiles, donc on les cible sur le vital.

67. What is contract testing?
Reponse: Le contract testing verifie que producteurs et consommateurs d'API respectent un contrat commun. Il detecte les ruptures d'interface avant integration globale.

68. What is consumer-driven contract testing?
Reponse: Les contrats sont definis par les besoins des consommateurs, puis verifies cote fournisseur. Cela limite les regressions sur usages reels et fluidifie les evolutions d'API.

69. What is WireMock?
Reponse: WireMock simule des services HTTP externes avec stubs realistes, scenarios et verification de requetes. Tres utile pour tests d'integration fiables sans dependre d'APIs tierces.

70. How to test REST APIs?
Reponse: Je teste codes HTTP, payloads, validation, erreurs, securite et idempotence. Outils typiques: MockMvc/WebTestClient pour slices, RestAssured pour integration. Les contrats OpenAPI servent de reference.

71. What is test slicing in Spring?
Reponse: Le slicing charge seulement une partie du contexte Spring (web, data, json...) pour tests plus rapides et focalises. C'est un excellent compromis entre unitaire et @SpringBootTest complet.

72. What is @WebMvcTest?
Reponse: Slice dediee couche web (controllers, serialisation, validation) sans charger toute l'application. On mocke les services pour tester le comportement HTTP precisement.

73. What is @DataJpaTest?
Reponse: Slice dediee couche persistence JPA (repositories, mappings, requetes). Elle valide le comportement ORM/SQL rapidement, idealement avec base reelle containerisee.

74. How to mock external services?
Reponse: Selon niveau de test: mocks clients, WireMock, fake servers, ou environnements ephemeres. Je prefere simulations proches du reel pour les flux critiques.

75. When should integration tests be avoided?
Reponse: A eviter quand la logique est purement algorithmique locale et couverte en unitaire. Sinon, il vaut mieux optimiser leur cout que les supprimer. En produit critique, manquer d'integration tests est risqué.

76. What is performance testing?
Reponse: C'est l'evaluation du comportement sous charge (latence, debit, erreurs, ressources) pour valider les SLOs. Elle doit etre scenario-driven, pas juste "bombarder" des endpoints.

77. What is Gatling used for?
Reponse: Gatling sert a simuler des charges realistes et mesurer performance/scalabilite d'APIs et applications. Son DSL code facilite versioning et integration CI.

78. What is load vs stress testing?
Reponse: Load testing valide le systeme a charge attendue. Stress testing pousse au-dela pour observer le point de rupture et le comportement de degradation. Les deux sont necessaires pour resilence.

79. What is test parallelization?
Reponse: Execution concurrente des tests pour reduire le temps total de pipeline. Elle exige isolation stricte des tests et ressources partagees bien gerees.

80. How to speed up test execution?
Reponse: Slicing, parallelisation, cache dependencies, reduction I/O, conteneurs reutilisables, suppression des sleeps, et classification par criticite. Je mesure en continu le temps par suite pour cibler les gains.

81. What is CI/CD?
Reponse: CI/CD automatise integration, verification et livraison/deploiement du code. Objectif: livrer souvent, de facon fiable et reproductible.

82. Difference between CI and CD.
Reponse: CI = integration continue avec builds/tests frequents. CD = delivery/deployment continue jusqu'en preprod/prod selon strategie de release.

83. What is a CI pipeline?
Reponse: Sequence automatisee d'etapes qui transforme un commit en artefact verifie (build, tests, qualite, securite). Elle est la colonne vertebrale de l'ingenierie logicielle moderne.

84. What are pipeline stages?
Reponse: Stages classiques: checkout, build, unit tests, integration tests, scans securite/qualite, packaging, publication artefact, deploiement, verification post-deploiement.

85. What is build automation?
Reponse: Automatiser compilation, tests, packaging et versioning via outils (Maven/Gradle, npm, etc.). Cela elimine variations manuelles et augmente reproductibilite.

86. What is artifact repository?
Reponse: Depot central d'artefacts versionnes (jar, images, packages) avec controle d'acces et retention. Il garantit tracabilite et promotions fiables entre environnements.

87. What is blue-green deployment?
Reponse: Deux environnements identiques, trafic bascule de blue a green apres validation. Rollback rapide et risque reduit, au prix de ressources dupliquees temporairement.

88. What is canary deployment?
Reponse: Deploiement progressif sur petit pourcentage d'utilisateurs puis augmentation si metriques saines. Excellente strategie pour limiter blast radius.

89. What is rollback strategy?
Reponse: Plan explicite de retour arriere: version precedente, migration DB reversible, feature flags et criteres declencheurs. Un rollback prepare sauve des incidents majeurs.

90. How to secure CI/CD pipelines?
Reponse: Principe de moindre privilege, secrets manager, signatures d'artefacts, scans dependencies/images, runners durcis, politiques d'approbation et audit complet. La supply chain est une cible prioritaire.

91. What is GitOps?
Reponse: GitOps pilote l'etat infra/app via Git comme source de verite, applique automatiquement par des agents. Benefices: traçabilite, auditabilite, rollback par commit.

92. What is infrastructure as code?
Reponse: IaC decrit infrastructure en code versionne (Terraform, Pulumi, etc.) pour provisioning reproductible. Cela reduit la derive de configuration et facilite revue/automatisation.

93. What is Docker in CI/CD?
Reponse: Docker standardise l'environnement build/run, limite les "works on my machine" et facilite promotions entre environnements. En pipeline, c'est la base des livraisons coherentes cloud-native.

94. What is Kubernetes deployment strategy?
Reponse: Strategies courantes: RollingUpdate, Blue-Green, Canary, A/B selon risque et SLA. Le choix depend criticite metier, fenetre de maintenance et maturite observabilite.

95. What is pipeline as code?
Reponse: Definition declarative des pipelines dans le repo (Jenkinsfile, GitHub Actions YAML, GitLab CI YAML). Cela apporte versioning, revue de code et reproductibilite.

96. How to handle secrets in CI/CD?
Reponse: Jamais en clair dans le repo. Utiliser vault/secrets manager, variables protegees, rotation reguliere, masquage logs et acces minimal par environnement.

97. What are quality gates?
Reponse: Seuils bloquants de qualite/sécurite (coverage minimal, bugs critiques, vulnérabilites, code smells). Ils evitent de propager de la dette en production.

98. What is SonarQube?
Reponse: Plateforme d'analyse statique qui mesure qualite (bugs, securite, dette, couverture) et applique quality gates. Je l'utilise comme garde-fou continu, pas comme simple dashboard.

99. What is continuous testing?
Reponse: Execution automatique de tests pertinents tout au long du cycle de delivery, du commit a la prod. But: detecter tot, corriger vite, livrer en confiance.

100. What are common CI/CD pitfalls?
Reponse: Pipelines trop lentes, tests flakys, absence de rollback, secrets mal geres, quality gates contournes, observabilite insuffisante post-deploiement. Une bonne CI/CD est un produit interne, pas juste un script.