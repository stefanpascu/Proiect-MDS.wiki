 Aici voi enumera părțile din procesul de dezvoltare software:

 * User stories, backlog creation: [User Stories](https://github.com/stefanpascu/Proiect-MDS/wiki/User-Stories), Backlog-ul se poate vedea aici.
 * UML: Poza, sau varianta din diagrams (necesită conectare cu Google Drive).
 * Source control: tot proiectul se află pe github, commit-urile și branch-urile se pot vedea pe pagina principală.
 * Teste Automate: în folder-ul de teste definit de Android Studio.
 * Bug reporting: issue-urile #21 și #31.
 * Folosirea unui Build Tool: am folosit Gradle din cadrul Android Studio.
 * Refactoring, Code Standards: pentru Refactoring: în acest commit s-a creat o clasă de bază din care au fost extinse regiunile din București. Noua clasă a fost creată pentru că regiunile aveau mult cod comun. Pentru Code Standards am urmat ghidul de la Google (cu anumite modificări).
 * Design Patterns: Aplicațiile Android sunt strâns legate de pattern-ul "Model-View-Controller". În cazul nostru am avut:
 * Model - Clasa User
 * View - Layout-ul Aplicației
 * Control - Activitățile Aplicației
