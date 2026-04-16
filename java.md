1. What are the main features introduced in Java 8?
Reponse: Java 8 a introduit les lambdas, les interfaces fonctionnelles, la Stream API, Optional, les default/static methods dans les interfaces, et la nouvelle API date/heure java.time. C'est une version fondatrice car elle a change le style de code vers plus declaratif et plus expressif. En entretien senior, je souligne surtout l'impact sur lisibilite et performance des traitements de collections.

2. What is a lambda expression and how does it work internally?
Reponse: Une lambda est une fonction anonyme qui implemente une interface fonctionnelle. En interne, Java compile cela via invokedynamic et LambdaMetafactory, pas via une classe anonyme systematique comme avant. Cela reduit le bruit syntaxique et permet des optimisations runtime plus efficaces.

3. What are functional interfaces?
Reponse: Une interface fonctionnelle expose exactement une methode abstraite (SAM: Single Abstract Method), meme si elle peut avoir des default/static methods. Elle sert de cible aux lambdas et method references. @FunctionalInterface est une bonne pratique pour verrouiller le contrat.

4. Difference between Predicate, Function, Consumer, Supplier.
Reponse: Predicate<T> teste et retourne boolean; Function<T,R> transforme T vers R; Consumer<T> consomme sans retour; Supplier<T> fournit une valeur sans entree. Le choix precise l'intention du code. En design propre, nommer le bon type evite des ambiguities.

5. What is the Stream API?
Reponse: La Stream API permet de traiter des flux de donnees de facon declarative (filter, map, reduce, collect). Elle separe le "quoi" du "comment" et facilite la composition d'operations. C'est puissant pour pipelines lisibles et potentiellement parallelisables.

6. How streams differ from collections?
Reponse: Une collection stocke des donnees; un stream decrit un calcul sur des donnees. Un stream est consomme une seule fois, ne modifie pas necessairement la source, et supporte l'evaluation paresseuse. Les collections sont structures de donnees, les streams sont modeles de traitement.

7. Intermediate vs terminal operations in streams.
Reponse: Les operations intermediaires (map, filter, sorted) construisent le pipeline et retournent un stream. Les terminales (collect, forEach, reduce, count) declenchent l'execution. Sans operation terminale, rien ne s'execute.

8. What is lazy evaluation in streams?
Reponse: L'evaluation paresseuse signifie que les operations sont differees jusqu'a la terminale, et executees element par element. Cela peut reduire le travail effectif (short-circuit avec findFirst, anyMatch). C'est un levier de performance et de lisibilite.

9. What is Optional and why use it?
Reponse: Optional encapsule une valeur potentiellement absente pour expliciter l'absence plutot que propager des null implicites. Il force un traitement explicite (map, orElse, orElseThrow). Je l'utilise surtout en valeur de retour, pas comme champ d'entite.

10. Common pitfalls of Optional.
Reponse: Pieges courants: utiliser Optional dans les champs/DTO, appeler get() sans verification, utiliser Optional partout y compris en parametres, surutiliser orElse avec cout inutile. Optional est un outil de contrat d'API, pas une religion.

11. What is method reference in Java 8?
Reponse: Une method reference est un raccourci de lambda quand on appelle une methode existante (Class::staticMethod, obj::instanceMethod, Class::instanceMethod, Class::new). Cela rend le code plus concis quand l'intention est evidente.

12. What is default method in interfaces?
Reponse: Une default method fournit une implementation dans une interface. Elle a permis d'evoluer des APIs sans casser les implementations existantes. Je l'utilise pour comportement utilitaire coherent, pas pour logique metier lourde.

13. What is static method in interfaces?
Reponse: Les methodes statiques dans interfaces permettent d'ajouter des helpers lies au contrat, sans classe utilitaire separee. Elles s'appellent via le nom de l'interface. C'est utile pour regrouper des operations de fabrique/validation.

14. How does forEach work internally?
Reponse: forEach est une operation terminale qui applique un Consumer a chaque element. Sur stream sequentiel, l'ordre depend de la source; sur stream parallele, l'ordre n'est pas garanti sauf forEachOrdered. En pratique, je reserve forEach aux side effects explicites.

15. Difference between map and flatMap.
Reponse: map transforme un element en un element (1 -> 1). flatMap transforme un element en structure multiple puis l'aplatit (1 -> N). flatMap est central pour eviter des structures imbriquees (Stream<Stream<T>>).

16. What is parallel stream?
Reponse: Un parallel stream execute le pipeline sur plusieurs threads via le ForkJoinPool commun. Il peut accelerer certains traitements CPU-bound volumineux. Mais il introduit cout de partition, synchronisation, et non-determinisme d'ordre.

17. When should you avoid parallel streams?
Reponse: A eviter pour petits jeux de donnees, operations I/O bloquantes, logique avec etat partage, besoin d'ordre strict, ou environnement serveur deja fortement concurrent. Sans mesure de perf, paralleliser est souvent contre-productif.

18. What is Spliterator?
Reponse: Spliterator est l'iterateur avance utilise par les streams pour parcourir et partitionner les donnees efficacement. Ses caracteristiques (SIZED, ORDERED, IMMUTABLE...) guident les optimisations. Il est cle pour le parallelisme interne des streams.

19. What is CompletableFuture?
Reponse: CompletableFuture represente un calcul asynchrone composable avec chainage (thenApply, thenCompose), combinaison (allOf, anyOf) et gestion d'erreurs. C'est un outil majeur pour orchestration non bloquante en Java moderne.

20. Difference between Future and CompletableFuture.
Reponse: Future est limite: resultat + attente bloquante, peu de composition. CompletableFuture ajoute composition declarative, callbacks, pipeline async et meilleure gestion d'exceptions. En architecture moderne, CompletableFuture est bien plus expressif.

21. What improvements came in Java 9?
Reponse: Java 9 a apporte JPMS (modules), jshell, jlink, API streams enrichies (takeWhile, dropWhile, ofNullable), et diverses optimisations JVM/GC. C'est une release structurante pour modularite et outillage runtime.

22. What is JPMS (Java Platform Module System)?
Reponse: JPMS introduit les modules avec des dependances explicites via module-info.java. Il ameliore encapsulation, temps de demarrage, securite et maintenance des gros systemes. Migration progressive recommandee pour les monolithes anciens.

23. What is jlink?
Reponse: jlink construit une image runtime Java minimale contenant seulement les modules necessaires a l'application. Resultat: distribution plus legere, startup potentiellement meilleur, surface d'attaque reduite. Tres utile pour containers.

24. What is jshell?
Reponse: jshell est un REPL Java pour experimentation rapide, prototypage et exploration API sans projet complet. C'est excellent pour tester une idee en quelques secondes.

25. What are private methods in interfaces?
Reponse: Depuis Java 9, une interface peut avoir des methodes privees pour factoriser du code entre default/static methods. Cela evite duplication interne tout en gardant une API publique propre.

26. What are key features introduced in Java 11?
Reponse: Java 11 (LTS) a apporte HttpClient standard, String API enrichie, var en lambda (JEP 323), suppression de modules historiques Java EE/CORBA, et nombreuses optimisations perf/GC. C'est une base LTS tres adoptee.

27. What is new String API in Java 11?
Reponse: Nouvelles methodes utiles: isBlank(), lines(), strip()/stripLeading()/stripTrailing(), repeat(). Elles simplifient du code utilitaire frequent et reduisent la dependance a des libs externes pour des operations basiques.

28. What is HttpClient API?
Reponse: java.net.http.HttpClient (standard) supporte HTTP/1.1 et HTTP/2, sync/async, WebSocket, redirections et timeout. C'est le remplaçant moderne de HttpURLConnection, mieux integre avec CompletableFuture.

29. What is var keyword and when to use it?
Reponse: var permet l'inference de type local pour variables locales, avec type fixe a la compilation. Je l'utilise quand le type est evident a droite (new ArrayList<String>(), appels API tres clairs). Sinon, je garde le type explicite pour la lisibilite.

30. Pros and cons of var.
Reponse: Avantages: moins de bruit, code plus concis. Inconvenients: perte de clarte si type implicite non evident, risques de mauvaises interpretations en review. Regle senior: preferer la lisibilite, pas la concision absolue.

31. What are the main features of Java 17?
Reponse: Java 17 (LTS) inclut records (finalises), sealed classes (finalisees), pattern matching pour instanceof, text blocks, switch expressions (introduites avant puis consolidees), et nombreuses ameliorations JVM/GC. C'est une excellente base enterprise.

32. What is sealed classes?
Reponse: Une sealed class/interface controle explicitement quelles classes peuvent l'etendre/implementer (permits). Cela renforce la modelisation de hierarchies fermees et la surete du pattern matching. Tres utile pour modeles de domaine fermes.

33. What is pattern matching for instanceof?
Reponse: Cette fonctionnalite permet de tester et binder en une seule expression: if (obj instanceof String s). Elle supprime casts redondants et reduit les erreurs. Le code gagne en clarte et securite de type.

34. What are records in Java?
Reponse: Les records sont des classes immuables concises pour porter des donnees (constructeur canonique, equals/hashCode/toString generes). Elles conviennent tres bien aux DTO, messages, resultats de requetes.

35. When to use records vs classes?
Reponse: J'utilise records pour modeles de donnees immuables simples sans comportement complexe. Je garde classes classiques pour invariants riches, heritage complexe, mutabilite controlee ou logique metier substantielle.

36. What is text block?
Reponse: Les text blocks (""" ... """) simplifient les chaines multilignes (SQL, JSON, templates). Ils ameliorent lisibilite et reduisent les sequences d'echappement verbeuses.

37. What is switch expression?
Reponse: Switch expression retourne une valeur, supporte syntaxe plus concise (->) et verifie l'exhaustivite selon le type. C'est plus sur et moins verbeux qu'un switch statement traditionnel.

38. What are hidden classes?
Reponse: Hidden classes sont des classes non decouvrables de facon classique, destinees aux frameworks runtime (generation dynamique). Elles ameliorent encapsulation et gestion de classes temporaires pour proxies/langages dynamiques.

39. What are the main features of Java 21?
Reponse: Java 21 (LTS) apporte notamment virtual threads, structured concurrency (preview), scoped values (preview), pattern matching for switch, record patterns, et diverses optimisations JVM/GC. C'est une release majeure pour la concurrence moderne.

40. What are virtual threads?
Reponse: Les virtual threads sont des threads legeres gerees par la JVM, permettant d'en creer un tres grand nombre avec faible cout memoire. Elles simplifient les architectures concurrentes I/O-bound sans passer obligatoirement au style reactif.

41. How virtual threads differ from platform threads?
Reponse: Les platform threads sont lies 1:1 a des threads OS, plus couteux. Les virtual threads sont multiplexees sur un petit pool de carrier threads. Resultat: meilleure scalabilite pour charges avec beaucoup d'attente I/O.

42. What is Project Loom?
Reponse: Loom est le projet OpenJDK qui introduit virtual threads, structured concurrency et scoped values. L'objectif est de rendre la concurrence massive plus simple, plus lisible et plus performante en Java.

43. What is structured concurrency?
Reponse: Structured concurrency organise les taches concurrentes comme une unite de travail coherent avec cycle de vie commun (annulation, propagation d'erreurs, join). Cela evite les taches orphelines et simplifie le debugging.

44. What is ScopedValue?
Reponse: ScopedValue est un mecanisme (preview) pour partager une valeur en lecture seule dans une portee d'execution, particulierement utile avec virtual threads. Il remplace certains usages fragiles de ThreadLocal en modele concurrent moderne.

45. What is pattern matching for switch?
Reponse: Cette evolution permet de matcher directement des types et formes dans switch, avec verification d'exhaustivite. On obtient un code plus declaratif, moins de casts et une meilleure securite de type.

46. What is record pattern?
Reponse: Les record patterns permettent de decomposer un record dans le pattern lui-meme (destructuring). C'est puissant pour extraction de donnees claire dans switch/if, surtout combine avec sealed hierarchies.

47. What is string template (preview)?
Reponse: String Templates (preview) offrent une interpolation de chaines plus sure et composable, avec controle de traitement (formatage, validation, prevention injection selon processeur). C'est une evolution importante pour generer des textes/SQL/templates de facon fiable.

48. How does Java 21 improve performance?
Reponse: Gains via virtual threads (meilleure utilisation ressources pour I/O), optimisations JVM/JIT/GC, et modeles de concurrence mieux structures qui reduisent blocages et overhead applicatif. Le vrai gain se valide toujours avec benchmarks de charge realiste.

49. Migration challenges from Java 8 to 21.
Reponse: Defis typiques: dependances obsoletes, APIs supprimees (Java EE modules), warnings/reflexion stricte, upgrades build tools, tests flaky apres changement de runtime, et adaptation des standards d'equipe. Une migration par etapes LTS (8->11->17->21) reduit le risque.

50. Which Java version should you use in production and why?
Reponse: En 2026, je recommande Java 21 LTS pour nouveaux projets: support long terme, virtual threads, language features modernes et ecosysteme mature. Pour un legacy stable, Java 17 LTS reste un bon palier. Le choix final depend du support vendor, des libs critiques et du niveau de preparation equipe.
