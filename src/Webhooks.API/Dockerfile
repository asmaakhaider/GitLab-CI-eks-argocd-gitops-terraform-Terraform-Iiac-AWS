FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /app

COPY *.sln .
COPY . .
# Aller dans le bon répertoire contenant le fichier .csproj
WORKDIR /app/src/Webhooks.API
RUN dotnet restore

RUN dotnet publish -c Release -o out

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
COPY --from=build /app/src/Webhooks.API/out ./

# Optional: Set this here if not setting it from docker-compose.yml
# ENV ASPNETCORE_ENVIRONMENT Development

ENTRYPOINT ["dotnet", "Webhooks.API.dll"]
# il faut que en build dans le dossier que il ya fichier snl
 # docker build --pull -t webhooks-api -f src/Webhooks.API/Dockerfile .
 # docker ps pour verifier les images
 

