FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /app

COPY *.sln .
COPY . .
# Aller dans le bon répertoire contenant le fichier .csproj
WORKDIR /app/src/Identity.API

RUN dotnet nuget locals all --clear

RUN dotnet restore

# Install LibMan globally, add it to PATH, and restore libraries in a single RUN command
RUN dotnet tool install -g Microsoft.Web.LibraryManager.Cli && \
    export PATH="$PATH:/root/.dotnet/tools" && \
    libman restore
    
RUN dotnet publish -c Release -o out

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
COPY --from=build /app/src/Identity.API/out ./

# Optional: Set this here if not setting it from docker-compose.yml
# ENV ASPNETCORE_ENVIRONMENT Development

ENTRYPOINT ["dotnet", "Identity.API.dll"]
# il faut que en build dans le dossier que il ya fichier snl
 # docker build --pull -t identity-api -f src/Identity.API/Dockerfile .
 # docker ps pour verifier les images
 

