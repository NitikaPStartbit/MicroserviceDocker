# ===== Build stage =====
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build-env
WORKDIR /app

# Copy everything and restore + publish
COPY . .  
RUN dotnet restore
RUN dotnet publish -c Release -o out

# ===== Runtime stage =====
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app

# Copy build output from previous stage
COPY --from=build-env /app/out .

ENV ASPNETCORE_URLS=http://+:8085


# Start the application
ENTRYPOINT ["dotnet", "ProductMicroserviceDocker.dll"]