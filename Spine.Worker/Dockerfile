# Build Stage
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY ["Spine.Worker/Spine.Worker.csproj", "Spine.Worker/"]
COPY ["Spine.Core/Spine.Core.csproj", "Spine.Core/"]
COPY ["Spine.Infrastructure/Spine.Infrastructure.csproj", "Spine.Infrastructure/"]
RUN dotnet restore "Spine.Worker/Spine.Worker.csproj"
COPY . .
WORKDIR "/src/Spine.Worker"
RUN dotnet publish -c Release -o /app

# Runtime Stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .

# 🔥 Copy the Worker's CA certificate into the runtime container
COPY Spine.Worker/ca.pem ./

ENTRYPOINT ["dotnet", "Spine.Worker.dll"]