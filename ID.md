__TOC__

= Introduction =
Un modèle de conception (ou design pattern) est une solution éprouvée à un problème récurrent dans la conception logicielle. Il ne s’agit pas d’un morceau de code prêt à l’emploi, mais d’un schéma général, d’une structure conceptuelle que les développeurs peuvent adapter à différents contextes. Les modèles de conception permettent d’améliorer la qualité du logiciel en rendant l’architecture plus claire, réutilisable, maintenable et cohérente. Ils servent également de langage commun entre développeurs, facilitant la communication et la compréhension des choix architecturaux.

= L'Injection de Dépendances (DI) =
<img align="right" src="https://github.com/Lou-Decamps/APP/blob/main/Capture%20d'%C3%A9cran%202025-12-04%20104943.png"/>

== 1. Le principe d'Inversion de Contrôle (IoC) ==
L’Inversion de Contrôle (IoC) est un principe qui modifie la manière dont les objets sont créés et gérés dans une application. Traditionnellement, sans IoC, une classe crée elle-même les objets dont elle a besoin pour fonctionner, ce qui rend le code plus rigide et fortement couplé. Avec l’IoC, ce n’est plus la classe qui s’occupe de ces créations : c’est un framework ou un conteneur spécialisé qui instancie les objets et les fournit automatiquement aux composants qui en dépendent. Ces objectifs sont : 
* '''Simplifier l’architecture''' : en confiant la création des objets à un framework ou un conteneur, le code devient plus clair et moins chargé par la gestion des dépendances.
* '''Séparer la logique métier de la logique de création''' : les classes se concentrent uniquement sur leurs fonctionnalités, tandis que le système IoC s’occupe de fournir les objets nécessaires.
* '''Rendre le code plus clair et plus adaptable''' : les composants deviennent plus faciles à modifier, remplacer ou étendre sans impacter le reste de l’application.

== 2. Les trois types d'injections ==
Il existe trois principales méthodes pour injecter des dépendances:

'''L’injection par constructeur''' est la plus recommandée, car elle garantit que toutes les dépendances nécessaires sont fournies dès la création de l’objet, ce qui renforce la cohérence et l’immutabilité de l’instance. 
{| class="wikitable" style="width:100%;"
! Pseudo-code commenté
! Java

|-
|
<pre>
class ServiceA {
    dependency serviceB   // Dépendance obligatoire

    // La dépendance est fournie dès la création
    constructor(serviceB) {
        this.serviceB = serviceB
    }

    run() {
        serviceB.execute()   // Utilisation sûre
    }
}

// --- Utilisation ---
serviceB = new ServiceB()
serviceA = new ServiceA(serviceB)
</pre>
|
<pre>
public class ServiceA {
    private final ServiceB serviceB;  // Dépendance obligatoire

    // Injection par constructeur
    public ServiceA(ServiceB serviceB) {
        this.serviceB = serviceB;
    }

    public void run() {
        serviceB.execute();
    }
}

// --- Utilisation ---
ServiceB serviceB = new ServiceB();
ServiceA serviceA = new ServiceA(serviceB);
</pre>
|}

'''L’injection par setter''' constitue une alternative utile pour les dépendances optionnelles ou susceptibles de changer au cours de la vie de l’objet ; elle permet une plus grande souplesse, mais impose davantage de précautions pour éviter les états incomplets. 
{| class="wikitable" style="width:100%;"
! Pseudo-code commenté
! Java

|-
|
<pre>
class ServiceA {
    dependency serviceB   // Dépendance optionnelle

    // Dépendance définie après création
    setServiceB(serviceB) {
        this.serviceB = serviceB
    }

    run() {
        if serviceB != null {     // Vérification nécessaire
            serviceB.execute()
        }
    }
}

// --- Utilisation ---
serviceA = new ServiceA()
serviceA.setServiceB(new ServiceB())
</pre>
|
<pre>
public class ServiceA {
    private ServiceB serviceB;  // Optionnel

    // Setter utilisé pour injecter plus tard
    public void setServiceB(ServiceB serviceB) {
        this.serviceB = serviceB;
    }

    public void run() {
        if (serviceB != null) {
            serviceB.execute();
        }
    }
}

// --- Utilisation ---
ServiceA serviceA = new ServiceA();
serviceA.setServiceB(new ServiceB());
</pre>
|}

Enfin, '''l’injection par champ''' est généralement déconseillée : elle rend les dépendances invisibles depuis l’extérieur, complique les tests et va à l’encontre des principes de modularité et d’encapsulation.

{| class="wikitable" style="width:100%;"
! Pseudo-code commenté
! Java

|-
|
<pre>
class ServiceA {

    @Inject
    dependency serviceB   // Le framework injecte automatiquement

    run() {
        serviceB.execute()
    }
}

// --- Utilisation ---
// Le framework crée l'objet et injecte automatiquement
serviceA = framework.create(ServiceA)
</pre>
|
<pre>
public class ServiceA {

    @Inject
    private ServiceB serviceB;  // Dépendance injectée automatiquement

    public void run() {
        serviceB.execute();
    }
}

// --- Utilisation ---
// Framework d'injection (Spring, CDI, etc.)
ServiceA serviceA = context.getBean(ServiceA.class);
</pre>
|}

== 3. Avantages ==

L’injection de dépendances apporte de nombreux avantages dans la conception logicielle. Elle améliore d’abord la testabilité, puisqu’il devient possible d’injecter facilement de faux objets ou des mocks lors des tests unitaires, sans modifier le code de production. Elle renforce également la flexibilité : le comportement d’un service peut être modifié très simplement, par exemple en remplaçant un système d’envoi d’e-mails par un envoi de SMS, sans toucher au code métier.

L’injection favorise aussi le découplage, car les classes ne dépendent plus d’implémentations concrètes mais d’interfaces ou de contrats abstraits, ce qui réduit les dépendances directes et améliore la maintenabilité. Enfin, elle augmente la modularité de l’application : chaque composant reste indépendant, interchangeable et peut évoluer sans impacter le reste du système. Ces qualités rendent l’architecture plus propre, plus stable et plus facile à faire évoluer.

== 4. Limites et mauvaises utilisations ==
Le Singleton présente plusieurs limites importantes dans une architecture logicielle. Il agit comme une variable globale, accessible depuis de nombreuses classes, ce qui augmente fortement le couplage et complique l’évolution du code. De plus, il rend les tests unitaires difficiles : il est souvent impossible de remplacer facilement l’instance unique par un faux objet dédié aux tests. Dans un contexte multi-thread, une implémentation incorrecte peut même conduire à la création accidentelle de plusieurs instances ou provoquer des problèmes de concurrence. Enfin, le Singleton est fréquemment utilisé par réflexe pour partager un objet, alors qu’une solution plus propre comme l’injection de dépendances ou l’utilisation d’une fabrique offrirait une architecture plus flexible et maintenable.

== 5. Frameworks et technologies ==

Les frameworks modernes reposent largement sur le principe de l’Inversion de Contrôle. Avec ce modèle, ce n’est plus l’application qui dirige directement le flot d’exécution, mais le framework lui-même, qui orchestre la création des objets, la gestion des dépendances et l’appel des composants. Ce fonctionnement est particulièrement répandu dans les applications déployées sur des serveurs d’applications, ceux-ci étant souvent construits autour de frameworks qui automatisent une grande partie de l’infrastructure logicielle. Grâce à ces technologies, l’architecture devient plus modulable, plus cohérente et plus simple à maintenir.
== 6. Exemples comparatifs ==
<img align="right" src="https://github.com/Lou-Decamps/APP/blob/main/Capture%20d'%C3%A9cran%202025-12-04%20110642.png"/>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
== 7. Sources ==
* [https://www.geeksforgeeks.org/system-design/dependency-injectiondi-design-pattern/?utm_source=chatgpt.com Dependency Injection - GeeksforGeeks]
* [https://medium.com/@brandoniscoding/comprendre-linjection-de-d%C3%A9pendance-di-et-son-impl%C3%A9mentation-dans-spring-boot-40f8dfe89720 Comprendre l’injection de dépendance - Medium]
* [https://www.mickael-martin-nevot.com/univ-amu/iut/but-informatique/qualite-de-developpement/ Qualité de développement - IUT AMU]
* [https://putaindecode.io/articles/injection-de-dependances-en-php/?utm_source=chatgpt.com Injection de dépendances en PHP - Putaindecode]
