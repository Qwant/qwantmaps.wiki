recherche de ville en langue locale

        Given je cherche la ville de Pampelune en Espagne
        Given je suis Français
        When je tape son nom espagnol "Pamplona"
        Then on doit me proposer la ville espagnole que je cherche
        Then le label doit être "Pampelune, Navarre, Espagne"


recherche de ville en langue locale

        Given je cherche la ville de Pampelune en Espagne
        Given je suis Français
        When je tape son nom basque "Iruña"
        Then on doit me proposer la ville espagnole que je cherche
        Then le label doit être "Pampelune, Navarre, Espagne"


recherche de ville en langue utilisateur

        Given je cherche la ville de Pampelune en Espagne
        Given je suis Français
        When je tape son nom en Français "Pampelune"
        Then on doit me proposer la ville espagnole que je cherche
        Then le label doit être "Pampelune, Navarre, Espagne"


recherche de POI en langue utilisateur

        Given je cherche le Colisée
        Given je suis Français
        When je tape "le Colisée"
        Then on doit me proposer le POI que je cherche
        Then le label doit être "Le Colisée, Piazza del Colosseo, Rome, Italie"


recherche de POI en langue locale

        Given je cherche le Colisée
        Given je suis Français
        When je tape "Colosseo"
        Then on doit me proposer le POI que je cherche
        Then le label doit être "Colisée, Piazza del Colosseo, Rome, Italie"


recherche de POI en langue autre

        Given je cherche le Colisée
        Given je suis Français
        When je tape "Colosseum"
        Then on doit me proposer le POI que je cherche
        Then le label doit être "Colisée, Piazza del Colosseo, Rome, Italie"


recherche de rue en langue locale

        Given je cherche la rue "Calle Zapatería" à Pampelune
        Given je suis Français
        When je tape "Zapateria kalea Iruña" (nom de rue en basque, nom de ville en basque)
        Then on doit me proposer la rue que je cherche
        Then le label doit être "Calle Zapatería, Pampelune, Espagne"


recherche de rue en langue locale

        Given je cherche la rue "Calle Zapatería" à Pampelune
        Given je suis Français
        When je tape "Calle Zapatería Pamplona" (nom de rue en espagnol, nom de ville en espagnol)
        Then on doit me proposer la rue que je cherche
        Then le label doit être "Calle Zapatería, Pampelune, Espagne"


recherche de rue en mélange de langues

        Given je cherche la rue "Calle Zapatería" à Pampelune
        Given je suis Français
        When je tape "Calle Zapatería Pampelune" (nom de rue en espagnol, nom de ville en français)
        Then on doit me proposer la rue que je cherche
        Then le label doit être "Calle Zapatería, Pampelune, Espagne"


recherche de rue en mélange de langues

        Given je cherche la rue "Calle Zapatería" à Pampelune
        Given je suis Français
        When je tape "Zapateria kalea Pampelune" (nom de rue en basque, nom de ville en français)
        Then on doit me proposer la rue que je cherche
        Then le label doit être "Calle Zapatería, Pampelune, Espagne"


recherche d'adresse en langue locale

        Given je cherche le 183 dans la rue "Via Santa Maria" à Pise
        Given je suis Français
        When je tape "Via Santa Maria, 183, Pisa"
        Then on doit me proposer l'adresse que je cherche
        Then le label doit être "Via Santa Maria, 183, Pise, Italie"


recherche d'adresse en langue utilisateur

        Given je cherche le 183 dans la rue "Via Santa Maria" à Pise
        Given je suis Français
        When je tape "183, Via Santa Maria, Pise"
        Then on doit me proposer l'adresse que je cherche
        Then le label doit être "Via Santa Maria, 183, Pise, Italie"


recherche d'adresse en langue utilisateur

        Given je cherche le 183 dans la rue "Via Santa Maria" à Pise
        Given je suis Français
        When je tape "Via Santa Maria, 183, Pise"
        Then on doit me proposer l'adresse que je cherche
        Then le label doit être "Via Santa Maria, 183, Pise, Italie"