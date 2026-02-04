# Lab5
def afficher_classe(classe):
    if not classe:
        print("La classe est vide.")
        return
    for index, (nom, age, note) in enumerate(classe, start=1):
        print(f"{index}. {nom} - {age} ans - note {note}")

def ajouter_etudiant(classe):
    nom = input("Nom : ").strip()
    try:
        age = int(input("Age : "))
        note = float(input("Note : "))
        classe.append([nom, age, note])
    except ValueError:
        print("Erreur: l'âge et la note doivent être des nombres.")

classe = [
    ["Alice", 20, 15.5],
    ["Bob", 19, 12.0],
    ["Charlie", 22, 16.0]
]

while True:
    print("\n1: Afficher | 2: Ajouter | 3: Supprimer | 4: Modifier | 5: Stats | q: Quitter")
    choix = input("Votre choix : ").lower().strip()

    if choix == '1':
        afficher_classe(classe)
    elif choix == '2':
        ajouter_etudiant(classe)
    elif choix == '3':
        afficher_classe(classe)
        try:
            idx = int(input("Numéro à supprimer : ")) - 1
            classe.pop(idx)
        except:
            print("Index invalide.")
    elif choix == '4':
        afficher_classe(classe)
        try:
            idx = int(input("Numéro à modifier : ")) - 1
            classe[idx][0] = input("Nouveau nom : ")
            classe[idx][1] = int(input("Nouvel âge : "))
            classe[idx][2] = float(input("Nouvelle note : "))
        except:
            print("Erreur de modification.")
    elif choix == '5':
        if classe:
            notes = [s[2] for s in classe]
            print(f"Moyenne: {sum(notes)/len(notes):.2f}")
            print(f"Meilleure note: {max(notes)}")
    elif choix == 'q':
        break
    else:
        print("Choix non valide.")
        
