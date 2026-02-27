# Vérifier si le serveur est en ligne
pg_isready

# Démarrer le serveur (si éteint)
sudo systemctl start postgresql

# Arrêter le serveur
sudo systemctl stop postgresql

# Statut détaillé
sudo systemctl status postgresql


# Entrer dans l'interface Postgres
sudo -u postgres psql

# --- COMMANDES À TAPER À L'INTÉRIEUR (avec le ;) ---

# Voir les bases existantes
\l

# Voir les utilisateurs existantes
\du

# Créer un nouvel utilisateur (Pilote)
CREATE USER mon_user WITH ENCRYPTED PASSWORD 'mon_pass';

# Créer la base de données dédiée
CREATE DATABASE ma_base_db OWNER mon_user;

# Quitter la console
\q


# Se placer dans le dossier du projet
cd /chemin/vers/ton/projet

# Installer le driver PostgreSQL
pnpm add pg

# Configurer le fichier .env (Modifier les valeurs correspondantes)
# DB_CONNECTION=postgres
# DB_HOST=127.0.0.1
# DB_PORT=5432
# DB_USER=mon_user
# DB_PASSWORD=mon_pass
# DB_DATABASE=ma_base_db

# Lancer la migration pour créer les tables
node ace migration:run



# Si Adonis dit "Permission Denied", lance ceci dans psql :
sudo -u postgres psql
ALTER DATABASE ma_base_db OWNER TO mon_user;
\q
