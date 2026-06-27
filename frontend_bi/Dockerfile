# frontend_bi/Dockerfile
FROM node:20-alpine

# Définir le répertoire de travail
WORKDIR /app

# Copier les fichiers de package
COPY package*.json ./

# Installer les dépendances
RUN npm install

# Copier le reste du code de l'application
COPY . .

# Exposer le port par défaut de Vite
EXPOSE 5173

# Lancer le serveur de développement Vite en exposant sur toutes les interfaces réseau (host)
CMD ["npm", "run", "dev", "--", "--host"]
