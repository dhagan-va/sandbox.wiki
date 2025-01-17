Welcome to the sandbox wiki!

name: Memory Test Workflow

on:
  push:
    branches:
      - main

jobs:
  memory-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Install .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '7.x'

      - name: Install dotnet-dump
        run: dotnet tool install -g dotnet-dump

      - name: Run Application and Collect Memory Dump
        run: |
          dotnet run --project YourConsoleApp &
          sleep 10
          dotnet-dump collect -p $(pgrep -n YourConsoleApp) -o memory_dump.dmp

      - name: Analyze Memory Dump
        run: |
          dotnet-dump analyze memory_dump.dmp
          echo "Analysis complete"


-------------

name: Containerized Memory Testing Workflow

on:
  push:
    branches:
      - main

jobs:
  memory-test:
    runs-on: ubuntu-latest

    steps:
      # Step 1: Check out the code
      - name: Checkout Code
        uses: actions/checkout@v3

      # Step 2: Set up Docker
      - name: Set up Docker
        uses: docker/setup-buildx-action@v2

      # Step 3: Build the Docker Image
      - name: Build Docker Image
        run: |
          docker build -t my-dotnet-app .

      # Step 4: Run the Application in Docker
      - name: Run Application in Docker
        run: |
          docker run -d --name dotnet-app my-dotnet-app
          sleep 10  # Let the app initialize

      # Step 5: Collect Memory Dump
      - name: Collect Memory Dump
        run: |
          app_pid=$(docker exec dotnet-app pgrep -n dotnet)
          docker exec dotnet-app dotnet-dump collect -p $app_pid -o /app/memory_dump.dmp
          docker cp dotnet-app:/app/memory_dump.dmp ./memory_dump.dmp

      # Step 6: Analyze the Memory Dump
      - name: Analyze Memory Dump
        run: |
          dotnet-dump analyze memory_dump.dmp <<EOF
          dumpheap
          gcroot <object_address>
          quit
          EOF


----------

   - name: Upload Memory Dump
        uses: actions/upload-artifact@v3
        with:
          name: memory-dump
          path: memory_dump.dmp

----------

'''
# Use the official .NET SDK image for build
FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /app

# Copy project files and restore dependencies
COPY *.csproj .
RUN dotnet restore

# Copy the rest of the application and build it
COPY . .
RUN dotnet publish -c Release -o /out

# Use the runtime image for the final application
FROM mcr.microsoft.com/dotnet/runtime:7.0
WORKDIR /app

# Install dotnet-dump tool
RUN dotnet tool install -g dotnet-dump

# Update PATH for dotnet tools
ENV PATH="$PATH:/root/.dotnet/tools"

# Copy the built application
COPY --from=build /out .

# Entry point for the application
ENTRYPOINT ["dotnet", "YourConsoleApp.dll"]

'''