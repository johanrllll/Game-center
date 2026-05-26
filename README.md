# Game-center
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>MultiGaming Info</title>
    <style>
        body {
            background-color: #1a1a1a;
            color: #e0e0e0;
            font-family: Arial, sans-serif;
            padding: 20px;
        }
        header h1 {
            color: #ffb703;
        }
        nav a {
            color: #ffb703;
            text-decoration: none;
            margin: 0 10px;
        }
        nav a:hover {
            text-decoration: underline;
        }
        section h2 {
            color: #8ecae6; /* Une couleur bleu clair pour les catégories */
            border-bottom: 1px solid #333;
            padding-bottom: 5px;
        }
        article {
            background-color: #2b2b2b;
            border-left: 5px solid #ffb703;
            padding: 15px;
            margin: 15px 0;
            border-radius: 5px;
        }
        button {
            background-color: #ffb703;
            color: #1a1a1a;
            border: none;
            padding: 8px 12px;
            font-weight: bold;
            border-radius: 4px;
            cursor: pointer;
        }
        button:hover {
            background-color: #fb8500;
        }
   /* Le style pour chaque bloc de commentaire posté */
.commentaire {
    background-color: #333;
    padding: 10px;
    border-radius: 4px;
    margin-bottom: 10px;
}

/* Le style pour la zone de texte où on écrit le message */
textarea {
    width: 100%;
    height: 60px;
    background-color: #2b2b2b;
    color: white;
    border: 1px solid #ffb703;
    border-radius: 4px;
    padding: 10px;
    box-sizing: border-box; /* Évite que la case dépasse de l'écran */
}

/* Le style pour la case où on écrit le pseudo */
input[type="text"] {
    background-color: #2b2b2b;
    color: white;
    border: 1px solid #ffb703;
    border-radius: 4px;
    padding: 8px;
} </style>
</head>
<body>

    <header>
        <h1>MultiGaming Info 🎮</h1>
        <p>Le hub des stratégies et astuces pour tous tes jeux préférés.</p>
        <nav>
            <a href="#">Accueil</a> | <a href="#">Shooters</a> | <a href="#">Survie</a>
        </nav>
    </header>

    <main>
        <section>
            <h2>Shooters Tactiques</h2>
            <article>
                <h3>Optimiser sa gestion d'inventaire</h3>
                <p><strong>Jeu :</strong> Arena Breakout | <strong>Par :</strong> Johan</p>
                <p>En mode tactique, chaque espace compte. Apprends à trier ton rig pour maximiser la valeur de ton loot.</p>        </article> 
    </section> <section>
        <h2>Jeux de Survie</h2>
        <article>
            <h3>Les 5 réflexes pour survivre au jour 1</h3>
            <p><strong>Jeu :</strong> Rust / DayZ | <strong>Par :</strong> Staff</p>
            <p>La première heure est cruciale. Trouve des ressources, fabrique un abri de fortune et cache-toi efficacement.</p>
            <button>Lire le guide</button>
        </article>
    </section>

    <section id="espace-commentaires">
        <h2>Avis de la communauté</h2>
        
        <div class="commentaire">
            <p><strong>GamerPro_225 :</strong> Super guide pour l'inventaire ! J'ai gagné une place folle dans mon rig.</p>
        </div>

        <div class="form-commentaire">
            <h3>Laisse un commentaire :</h3>
            <input type="text" placeholder="Ton pseudo..."><br><br>
            <textarea placeholder="Écris ton message ici..."></textarea><br><br>
            <button>Publier</button>
            </section> <script>
        const boutonPublier = document.querySelector('#espace-commentaires button');
        const zonePseudo = document.querySelector('#espace-commentaires input');
        const zoneMessage = document.querySelector('#espace-commentaires textarea');
        const boiteCommentaires = document.querySelector('#espace-commentaires');

        boutonPublier.addEventListener('click', function() {
            const pseudo = zonePseudo.value.trim();
            const message = zoneMessage.value.trim();

            if (pseudo === "" || message === "") {
                alert("Remplis ton pseudo et ton message d'abord !");
                return;
            }

            // Création du commentaire
            const nouveauDiv = document.createElement('div');
            nouveauDiv.className = 'commentaire';
            nouveauDiv.innerHTML = `<p><strong>${pseudo} :</strong> ${message}</p>`;

            // Insertion avant le formulaire
            const formulaire = document.querySelector('.form-commentaire');
            boiteCommentaires.insertBefore(nouveauDiv, formulaire);

            // On vide la zone de texte
            zoneMessage.value = "";
               });
    </script> 
    </main>
 </body>
 </html>
