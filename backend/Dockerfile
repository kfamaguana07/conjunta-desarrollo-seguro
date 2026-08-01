FROM node:20-alpine

WORKDIR /app

# Crear usuario no-root antes de copiar archivos
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copiar solo los archivos de dependencias e instalar
COPY package*.json ./
RUN npm install --omit=dev

# Copiar solo el código fuente necesario
COPY src/ ./src/

# Crear directorio de uploads y asignar permisos al usuario no-root
RUN mkdir -p uploads && chown -R appuser:appgroup /app

USER appuser

EXPOSE 4000

CMD ["node", "src/app.js"]
