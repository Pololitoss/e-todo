# Utilise une imagepour Node.js
FROM node:20-alpine

# Definit le dossier ou on travaille
WORKDIR /app

# Copie les fichiers package.json et package-lock.json
COPY todo/package*.json ./

# Installe les dependances
RUN npm install

# Copie tout le projet
COPY todo/ ./

# Build l'application Next.js
RUN npm run build

# Expose le port 3000
EXPOSE 3000

# Demarre l'application en mode dev
# remplacer "run", "dev" par "start" quand on sera en production
CMD ["npm", "run", "dev"] 