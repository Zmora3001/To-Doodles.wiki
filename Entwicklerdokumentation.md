Hier können für zukünftige Erweiterungen Erklärungen für die einzelnen Dateien mit angefügt werden, um einen reibungslosen Übergang zu den kommenden DLC's zu ermöglichen.<br><br>
Dafür hier eine kurze Erklärung für die schon bestehenden Dateien:<br>

# UI
MainWindow.xaml <br>
-> Das UI für das MainWindow das geöffnet wird sobald man die App öffnet <br> <br>

MainWindow.xaml.cs <br>
-> Logik für die Buttonfunktionalität hinter der MainWindow <br> <br>

TaskUI.xaml <br> 
-> UI Fenster welches angezeigt wird, wenn man eine neue Task erstellt (TaskUI.xaml.cs = Logik für Buttonfunktionalität) <br> <br>

EditTaskUI.xaml <br>
-> UI Fenster dafür wenn man eine bestehende Task bearbeiten will (TaskUI.xaml.cs = Logik dafür) <br> <br>


# Code
Task.cs <br>
-> beinhaltet die Klasse Task und alles was für ihre Eigenschaften notwendig ist <br> <br>

TaskManager.cs <br>
-> beinhaltet die speichern und löschen Funktionen <br> <br>

TaskStorage.cs <br>
-> beinhaltet die Listenumsetzung der Tasks und damit den Speicher der Active und Complete Tasks <br> <br>

Skill.cs <br>
-> beinhaltet das Leveling System <br> <br>

AppState.cs <br>
-> Speichert global die Erfahrungspunkte für die ganzen Skills und rechnet sie in die jeweiligen Level um <br> <br>
