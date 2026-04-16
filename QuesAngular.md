1. What is Angular architecture at a high level?
Reponse: Angular est un framework front complet base sur composants, templates, DI, routing, forms et HttpClient. L'architecture typique est couche presentation (components), couche orchestration (services/facades), couche acces donnees (clients API). En senior, je structure par feature (vertical slices) pour limiter le couplage et scaler les equipes.

2. Difference between Angular and AngularJS.
Reponse: AngularJS (1.x) est base sur digest cycle, controllers et scope; Angular (2+) est TypeScript-first, base composant, compilation AOT, RxJS et perf superieure. Angular moderne apporte tooling, typage fort, meilleure maintenabilite enterprise. En migration, je traite d'abord la dette architecture avant la syntaxe.

3. Explain NgModules and their purpose.
Reponse: Les NgModules ont historiquement servi a regrouper declarations, imports, providers et bootstrap. Ils structurent les frontieres fonctionnelles et l'injection. Avec l'arrivee des standalone components, leur role baisse, mais ils restent presents sur beaucoup de bases legacy.

4. What is the role of BrowserModule vs CommonModule?
Reponse: BrowserModule est importe une seule fois dans le module racine (services runtime navigateur + bootstrap). CommonModule expose les directives/pipes communes (*ngIf, *ngFor, etc.) pour les modules/feature modules. Regle cle: BrowserModule uniquement a la racine.

5. What is standalone components in Angular?
Reponse: Les standalone components permettent de se passer de NgModule pour declarer un composant. On importe directement dependances (components, directives, pipes) au niveau composant/route. Cela simplifie l'architecture, la lisibilite et le lazy loading granulaire.

6. How Angular bootstraps an application?
Reponse: Angular initialise la plateforme, instancie le root component (ou AppModule selon approche), cree l'arbre d'injection et demarre le moteur de rendu/changement d'etat. Avec bootstrapApplication, le demarrage est plus direct et moderne.

7. What is Angular compiler (AOT vs JIT)?
Reponse: JIT compile au runtime (utile dev), AOT compile au build (prod) avec templates precompiles, startup plus rapide, bundles plus petits et erreurs detectees plus tot. En production, AOT est standard pour perf et securite.

8. How does Angular dependency injection work internally?
Reponse: Angular maintient des injecteurs hierarchiques qui resolvent un token en remontant l'arbre jusqu'a trouver un provider. La resolution est optimisee et scope-aware (component, route, root). Cela permet d'isoler ou partager des services selon le besoin.

9. What are hierarchical injectors?
Reponse: Ce sont des injecteurs empiles par contexte (root, module/route, composant). Un provider local override le parent. C'est utile pour scoper de l'etat par feature, eviter du global inutile et reduire les effets de bord.

10. What is providedIn in services?
Reponse: providedIn configure le scope d'injection directement dans @Injectable (ex: 'root', 'platform', 'any'). Avantage majeur: tree-shaking des services non utilises. Je privilegie providedIn: 'root' sauf besoin de scope specifique.

11. Lifecycle hooks in Angular (detailed use cases).
Reponse: ngOnChanges pour reagir aux @Input, ngOnInit pour init metier, ngAfterViewInit pour acceder a la vue/enfants, ngOnDestroy pour cleanup subscriptions/listeners. En senior, je distingue clairement initialisation, reaction aux changements et liberation ressources.

12. Difference between ngOnInit and constructor.
Reponse: Le constructor sert a l'injection et a l'initialisation minimale de l'objet. ngOnInit intervient quand les bindings sont prets, donc pour logique dependante du contexte Angular. Je garde le constructor le plus leger possible.

13. What is change detection?
Reponse: C'est le mecanisme qui met a jour le DOM en fonction de l'etat des composants. Angular evalue les bindings et propage les changements selon strategie choisie. Comprendre ce cycle est indispensable pour diagnostiquer les lenteurs UI.

14. Default vs OnPush change detection strategy.
Reponse: Default verifie large, simple mais potentiellement couteux. OnPush limite la detection aux changements de reference, events locaux, async pipe, signaux et triggers explicites. En app enterprise, OnPush est souvent la base pour maitriser la performance.

15. How Angular detects changes internally (Zone.js)?
Reponse: Zone.js intercepte les taches async (events, timers, XHR) et notifie Angular pour lancer un cycle de change detection. C'est pratique mais peut surdeclencher. Les versions recentes permettent des approches plus fines (signals, zoneless).

16. What are signals in Angular (new reactivity model)?
Reponse: Les signals introduisent une reactivite fine-grain basee sur lecture/ecriture de valeurs reactives (signal, computed, effect). Cela reduit le travail de detection global et simplifie certains patterns RxJS pour l'etat local UI. Je les combine avec RxJS pour flux async reseau.

17. Input vs Output decorators.
Reponse: @Input passe des donnees parent -> enfant; @Output emet des evenements enfant -> parent via EventEmitter. Ce contrat explicite facilite la composition et limite les couplages implicites entre composants.

18. ViewChild vs ContentChild.
Reponse: ViewChild cible des elements/composants de la vue interne du composant. ContentChild cible du contenu projete via ng-content. La difference est essentielle pour maitriser encapsulation vs projection.

19. ng-content vs ng-template vs ng-container.
Reponse: ng-content projette du contenu externe; ng-template definit un template inert reutilisable; ng-container groupe sans noeud DOM additionnel. Bien utilises, ils permettent des composants flexibles et propres cote DOM.

20. Structural vs Attribute directives.
Reponse: Les directives structurelles changent la structure DOM (*ngIf, *ngFor), les directives d'attribut modifient apparence/comportement (ngClass, ngStyle, custom). Le choix impacte perf, lisibilite et semantique du template.

21. Explain all types of data binding.
Reponse: Interpolation {{ }}, property binding [prop], event binding (event), two-way [(ngModel)] et binding de classes/styles. En senior, je vise des templates declaratifs, predecibles et pauvres en logique imperative.

22. Two-way binding under the hood.
Reponse: C'est une combinaison property + event binding, par convention [value] + (valueChange). ngModel encapsule ce pattern avec ControlValueAccessor. C'est pratique, mais je prefere Reactive Forms pour les cas complexes.

23. Template-driven vs Reactive forms.
Reponse: Template-driven est simple pour petits formulaires, mais moins scalable/testable. Reactive Forms offre modele explicite, validation composable, testabilite et dynamique avancee. En enterprise, Reactive Forms est generalement le standard.

24. FormControl vs FormGroup vs FormArray.
Reponse: FormControl represente un champ, FormGroup un objet de champs nommes, FormArray une liste dynamique de controles/groupes. La bonne structure des forms conditionne lisibilite, validation et serialisation.

25. Custom validators.
Reponse: Un validateur custom encode une regle metier non couverte par les validateurs natifs. Il retourne null si valide sinon un objet d'erreur typé. Je factorise ces validateurs pour mutualisation et cohérence metier.

26. Async validators.
Reponse: Les validateurs async couvrent des controles externes (unicite email, droits, disponibilite). Ils renvoient un Observable/Promise et doivent etre debouncés/cancelables pour eviter surcharge reseau.

27. ControlValueAccessor (why and how).
Reponse: CVA permet d'integrer des composants custom dans l'API Forms Angular comme des inputs natifs. On implemente writeValue, registerOnChange, registerOnTouched, setDisabledState. C'est cle pour construire une librairie UI reusable.

28. Form performance optimization.
Reponse: Leviers: OnPush, updateOn ('blur'/'submit'), debouncing, validation differée, trackBy, sous-composants de formulaire et suppression du travail template inutile. Je profile toujours avant d'optimiser.

29. Dynamic forms implementation.
Reponse: On decrit le formulaire via metadonnees/schema et on construit FormGroup/FormArray dynamiquement. Cela accelere l'evolution produit sur des formulaires variables. Je separe schema, rendering et logique metier pour maintenir la clarté.

30. Handling large forms efficiently.
Reponse: Je decoupe en sections lazy, validation progressive, persistance partielle et autosave controlé. J'evite de recalculer tout le formulaire a chaque frappe. L'objectif est UX fluide + architecture maintenable.

31. What is RxJS and why Angular uses it?
Reponse: RxJS est une librairie de programmation reactive basee sur Observables, ideale pour flux async multi-evenements. Angular l'utilise nativement (HttpClient, router, forms). Elle offre composition, annulation, retry et transformation elegantement.

32. Observable vs Promise.
Reponse: Promise = une valeur unique, eager, non cancelable standard. Observable = flux de valeurs, lazy, cancelable, composable via operators. Pour UI riche et events continus, Observable est nettement superieur.

33. Subject vs BehaviorSubject vs ReplaySubject.
Reponse: Subject emet aux abonnés courants, BehaviorSubject conserve la derniere valeur, ReplaySubject rejoue N valeurs precedentes. Choix senior: BehaviourSubject pour etat courant simple, Replay avec prudence memoire.

34. switchMap vs mergeMap vs concatMap vs exhaustMap.
Reponse: switchMap annule precedent (recherche instantanee), mergeMap parallelise, concatMap serialize, exhaustMap ignore nouveaux tant que courant actif. Le bon operator depend du contrat metier (ordre, annulation, debit).

35. shareReplay use cases.
Reponse: shareReplay mutualise une source couteuse (HTTP/config) et rejoue dernier resultat aux nouveaux abonnés. Tres utile pour eviter appels dupliques. Je precise refCount/reset pour eviter stale cache et fuites memoire.

36. How to avoid memory leaks in Angular?
Reponse: Cleanup subscriptions/listeners, usage d'async pipe, takeUntilDestroyed, eviter references globales et closures longues. En review, je traque tout ce qui survit au composant sans raison metier.

37. takeUntil pattern.
Reponse: Pattern classique: un Subject de destruction emet en ngOnDestroy pour terminer les flux. En Angular recent, takeUntilDestroyed simplifie et fiabilise. Le principe reste: controler explicitement la duree de vie des subscriptions.

38. State management approaches in Angular.
Reponse: Etat local composant, services avec RxJS/signals, store global (NgRx, Akita, NGXS), ou facade pattern hybride. Je choisis la solution la plus simple qui couvre la complexite reelle du domaine.

39. NgRx architecture.
Reponse: NgRx suit unidirectional data flow: actions -> reducers -> state -> selectors, avec effects pour side effects async. C'est tres robuste pour apps complexes et equipes nombreuses. Cout: boilerplate et courbe d'apprentissage.

40. When to avoid NgRx?
Reponse: Je l'evite sur apps petites/moyennes sans complexite d'etat partage, ou quand time-to-market prime. Un service stateful bien pense suffit souvent. Utiliser NgRx trop tot peut ralentir inutilement.

41. How HttpClient works internally?
Reponse: HttpClient construit une requete immutable, passe par la chaine d'interceptors, puis un backend (XHR/fetch) execute et renvoie un Observable. Tout est compose via RxJS, ce qui simplifie retry, cancel, mapping et gestion d'erreur.

42. Interceptors use cases.
Reponse: Cas typiques: ajout token, correlation ID, logs, retry global, mapping d'erreurs, cache conditionnel. Je garde les interceptors transverses et sans logique metier pour eviter le couplage caché.

43. Error handling strategies.
Reponse: Strategie multi-niveaux: handling local pour cas metier, handling global pour erreurs techniques, UX claire avec fallback. Je standardise les erreurs API (code, message, traceId) pour diagnostiquer rapidement.

44. Retry mechanism with RxJS.
Reponse: retry/retryWhen avec backoff exponentiel + jitter sur erreurs transitoires uniquement. Jamais de retry aveugle sur 4xx metier. Je borne tentatives et ajoute observabilite pour eviter les boucles silencieuses.

45. Caching HTTP requests.
Reponse: Cache memoization via shareReplay, store applicatif, HTTP cache headers ou service worker selon cas. Cle senior: politique d'invalidation explicite. Sans invalidation, le cache devient une source de bugs.

46. Handling multiple API calls.
Reponse: forkJoin pour parallele final, combineLatest pour flux continus, concatMap pour sequence dependante. Je modelise aussi les etats partiels de chargement/erreur pour une UX robuste.

47. REST vs GraphQL in Angular.
Reponse: REST est simple, cache-friendly, excellent pour ressources stables. GraphQL optimise l'agregation de donnees et evite over/under-fetching, mais ajoute complexite schema/gouvernance. Choix pilote par besoin produit, pas tendance.

48. How to cancel HTTP requests?
Reponse: Avec Observables, unsubscribe ou operators (switchMap) annulent les requetes precedentes. C'est essentiel sur recherche live et navigation rapide pour eviter races condition et charge inutile.

49. Secure API communication.
Reponse: TLS partout, tokens courts, validation stricte des reponses, CORS serre, CSP, sanitization et rotation des secrets. Cote front, je minimise la surface d'exposition et je journalise les incidents securite.

50. Upload/download files.
Reponse: Upload via FormData + reportProgress, gestion resume/retry pour gros fichiers. Download via blobs/streams avec controle du type et du nom. Je securise la validation MIME et les tailles cote serveur.

51. Angular Router architecture.
Reponse: Le router mappe URL -> arborescence de routes/composants, gere guards, resolvers, lazy loading et etat navigation. Je structure les routes par domaines fonctionnels et limites claires.

52. Lazy loading modules.
Reponse: Le lazy loading charge une feature a la demande via loadChildren/loadComponent. Cela reduit le bundle initial et accelere le premier rendu. C'est une optimisation fondamentale d'apps enterprise.

53. Preloading strategies.
Reponse: NoPreloading, PreloadAllModules ou strategie custom (priorites selon analytics). Je preload de maniere selective pour equilibrer TTI et fluidite navigation post-login.

54. Route guards (CanActivate, CanLoad, etc.).
Reponse: CanActivate controle acces, CanLoad/CanMatch bloque chargement route, CanDeactivate protege contre perte de modifications. Important: la securite reelle reste cote backend; guard = UX et defense complementaire.

55. Resolver vs Guard.
Reponse: Guard autorise/refuse navigation. Resolver precharge les donnees avant activation route. J'utilise resolver pour pages qui doivent arriver pretes, sinon chargement progressif dans composant.

56. Route reuse strategy.
Reponse: RouteReuseStrategy permet de conserver/restaurer des composants pour accelerer navigation et garder l'etat UI. A utiliser avec discipline pour eviter etats obsoletes et fuite memoire.

57. Handling deep linking.
Reponse: Deep links doivent etre stables, significatifs et restorer l'etat essentiel depuis l'URL. Je prefere params/query explicites plutot qu'etat implicite non partageable.

58. Passing data between routes.
Reponse: Options: path params, query params, fragment, route data statique, state navigation. Pour data critique ou partageable, je privilegie URL; pour data transitoire, state est acceptable.

59. Child routes vs auxiliary routes.
Reponse: Child routes modelisent hierarchie fonctionnelle; auxiliary routes affichent vues secondaires paralleles (ex: panneau lateral). Bien utiles, mais augmentent la complexite de navigation si surutilisees.

60. Navigation performance optimization.
Reponse: Optimiser bundles lazy, prefetch intelligent, minimiser resolvers bloquants, garder guards rapides, et reutiliser intelligemment les composants. J'analyse surtout le parcours utilisateur reel.

61. How to optimize Angular performance?
Reponse: Base line: AOT, build prod, budgets, lazy loading, OnPush/signals, trackBy, memoization et elimination du code mort. Ensuite, profiling CPU/memoire/reseau pour cibler les vrais goulots.

62. Change detection tuning.
Reponse: OnPush partout ou possible, markForCheck detectChanges avec parcimonie, eviter fonctions lourdes dans templates, extraire calculs en computed/selectors. Le tuning doit rester comprehensible pour l'equipe.

63. trackBy in ngFor.
Reponse: trackBy aide Angular a identifier les items stables et evite recréation DOM inutile. Sur listes volumineuses, le gain UX est net. Je track par identifiant metier immutable.

64. Lazy loading components.
Reponse: Avec loadComponent et standalone, on peut lazy-loader au niveau composant. Cela affine le code splitting et reduit le cout initial sans complexifier excessivement les routes.

65. Code splitting.
Reponse: Le code splitting decoupe l'application en chunks charges a la demande. Il reduit first load et améliore la perception de vitesse. Je surveille la granularite pour eviter trop de petits chunks.

66. Bundle size optimization.
Reponse: Suppression dependances lourdes, imports precis, analyse webpack/esbuild stats, optimisation assets/images, polyfills minimaux. Je fixe des budgets CI pour empecher les regressions progressives.

67. Tree shaking.
Reponse: Le tree shaking elimine le code non utilise lors du build. Il depend d'ES modules et d'importations propres. Je fuis les imports globaux qui cassent l'optimisation.

68. Web Workers in Angular.
Reponse: Les Web Workers deplacent calculs CPU-intensifs hors thread UI pour eviter blocages. Je les utilise pour parsing massif, chiffrement ou traitements lourds cote client.

69. Server-side rendering (Angular Universal).
Reponse: SSR rend le HTML cote serveur pour meilleur SEO et time-to-content. Il aide aussi la performance percue sur reseaux lents. Je gere soigneusement le code dependant du browser (window/document).

70. Hydration in Angular.
Reponse: L'hydration reconnecte l'app client au HTML pre-rendu sans rerender complet. Resultat: demarrage plus fluide et moins de flash visuel. C'est devenu un levier majeur de perf Angular moderne.

71. XSS protection in Angular.
Reponse: Angular echappe automatiquement les templates et sanitize les contextes sensibles. Le risque revient surtout via bypassSecurityTrust* mal utilise. Regle senior: ne jamais bypass sans justification securite documentee.

72. CSRF protection strategies.
Reponse: Pour auth cookie-based: token CSRF synchronizer/double submit + SameSite + verification serveur. Pour bearer tokens en header, risque CSRF reduit mais XSS reste critique.

73. DomSanitizer usage.
Reponse: DomSanitizer sert a valider/assainir contenus dynamiques dans contextes HTML, URL, style, resource URL. Les methods de bypass sont des exceptions, pas la norme. Je prefere toujours des sources de contenu de confiance.

74. Authentication in Angular apps.
Reponse: Angular gere principalement le flux UI/session, pas la securite definitive. Je combine OIDC/OAuth2, rafraichissement token controlé, guards, interceptors et gestion des expirations proprement.

75. JWT storage best practices.
Reponse: Eviter localStorage pour tokens sensibles si possible; preferer cookies HttpOnly/Secure/SameSite cote architecture globale. Si stockage JS necessaire, minimiser duree de vie et surface XSS.

76. Route protection strategies.
Reponse: Guards par role/scope, fallback UX propre, verifications server-side systematiques. Je considere la protection front comme une couche de confort, jamais une barriere de securite unique.

77. Secure local storage alternatives.
Reponse: Cookies HttpOnly, session server-side, Web Crypto pour donnees non secretes mais sensibles au repos, memoire volatile pour tokens courts. Le meilleur choix depend du modele de menace.

78. Content Security Policy (CSP).
Reponse: CSP limite les sources de scripts/styles/images et reduit impact XSS. Je deploie une politique stricte avec nonce/hash, puis j'ajuste via mode report-only avant enforcement total.

79. Handling sensitive data.
Reponse: Minimiser collecte/exposition, masquer en UI, ne jamais logger secrets/PII, chiffrer en transit et au repos, et appliquer principe de moindre privilege. L'aspect legal (RGPD) est integre des la conception.

80. Common Angular security pitfalls.
Reponse: Stockage token non maitrise, bypass sanitizer abusif, confiance excessive aux guards, dependances vulnerables non patchées, logs verbeux contenant secrets. Je traite securite comme un chantier continu.

81. Unit testing Angular components.
Reponse: Tester comportement, pas implementation interne: rendu conditionnel, interactions utilisateur, emissions d'evenements. J'isole les dependances et garde des tests lisibles, rapides, fiables.

82. TestBed usage.
Reponse: TestBed cree un mini-module de test pour configurer composants, providers et imports. Je le garde minimal pour accelerer execution et limiter la fragilite des tests.

83. Mocking services.
Reponse: Je mocke via classes fake, jest spies ou factories selon complexite. But: controler scenarios success/erreur/latence de facon deterministe. Les mocks doivent rester simples et explicites.

84. Testing Observables.
Reponse: On teste emissions, completion, erreurs et timings avec marbles ou fakeAsync selon contexte. Pour flux complexes, les marbles donnent une specification temporelle precise.

85. Integration testing.
Reponse: Les tests d'integration verifient collaboration composants+services+router+HTTP mocks. Ils capturent des bugs que l'unitaire ne voit pas tout en restant plus rapides que l'E2E.

86. E2E testing tools.
Reponse: Cypress et Playwright dominent aujourd'hui (stabilite, debugging, parallelisation). Protractor est obsolete. Je cible des parcours critiques metier, pas une couverture exhaustive fragile.

87. Jest vs Karma.
Reponse: Jest est rapide, moderne, DX excellente; Karma/Jasmine est historique Angular mais souvent plus lent et verbeux. Beaucoup d'equipes migrent vers Jest pour productivite CI.

88. Testing async code.
Reponse: fakeAsync/tick, waitForAsync, done, firstValueFrom selon cas. Le point cle est maitriser le timing pour eviter tests flakys. Je stabilise aussi les appels reseau via mocks stricts.

89. Code coverage strategies.
Reponse: La couverture est un indicateur, pas un objectif unique. Je privilegie couverture des chemins critiques (auth, paiement, workflows metier) et mutation testing ponctuel pour valider la qualite reelle.

90. CI testing pipelines.
Reponse: Pipeline mature: lint, unit, integration, e2e critiques, analyse securite et quality gates. Execution parallelisee et cache dependances pour rapidite. Tout echec bloque la promotion.

91. Micro frontend architecture with Angular.
Reponse: Les micro frontends decoupent le front par domaines deployables independamment. Gain: autonomie equipe; cout: coherence UX, gouvernance, contrats et complexite runtime. A adopter seulement si l'echelle organisationnelle le justifie.

92. Module federation.
Reponse: Module Federation permet de charger des modules distants a runtime entre apps. Tres utile pour micro frontends independants, avec partage controle de dependances. Je verrouille versions pour eviter conflits subtils.

93. Angular monorepo (Nx).
Reponse: Nx structure monorepo avec graph de dependances, generators, affected builds/tests et bibliotheques partagees. Il accelere CI et standardise les pratiques dans grandes organisations.

94. Design systems in Angular.
Reponse: Un design system formalise composants, tokens, patterns UX et regles d'accessibilite. En Angular, je le porte via librairie UI versionnee et documentation vivante (Storybook).

95. Reusable component libraries.
Reponse: Une bonne librairie reusable expose API stable, theming coherent, accessibilite native et tests solides. Je separe composants presentational des comportements metier pour maximiser reutilisation.

96. Internationalization (i18n).
Reponse: Angular supporte i18n compile-time et solutions runtime (transloco, ngx-translate). Je gere formats locaux (dates, nombres), direction RTL et fallback robuste des traductions.

97. Theming strategies.
Reponse: Theming via design tokens/CSS variables, themes light/dark/brand et composants compatibles. Je pense theming des la conception pour eviter dette visuelle ulterieure.

98. Logging in Angular apps.
Reponse: Logging front doit etre structure, contextualise (user/session/trace id) et limite en prod. Je centralise via service de logs avec niveaux et redaction des donnees sensibles.

99. Error tracking (Sentry, etc.).
Reponse: Outils comme Sentry capturent exceptions, stack traces, breadcrumbs et releases. C'est crucial pour relier bug utilisateur a une version exacte. J'ajoute source maps securisees et alerting intelligent.

100. Debugging production issues.
Reponse: Ma methode: reproduire via telemetry, isoler impact, corriger rapidement (feature flag/rollback), puis RCA documentee. Je croise logs, traces, perf front et erreurs backend pour trouver la cause racine sans intuition hasardeuse.
