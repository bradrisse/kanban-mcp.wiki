# Developer Guide

This guide is intended for developers who want to contribute to or modify the Kanban MCP project.

## Project Architecture

The Kanban MCP project consists of several key components:

1. **MCP Server**: A Node.js server that implements the MCP protocol and communicates with Planka
2. **Planka API Client**: A TypeScript client for interacting with the Planka API
3. **MCP Protocol Implementation**: Handlers for MCP requests and responses
4. **Docker Configuration**: For containerizing the application

### Directory Structure

```
kanban-mcp/
├── src/                    # Source code
│   ├── index.ts            # Entry point
│   ├── mcp/                # MCP protocol implementation
│   │   ├── handlers/       # Command handlers
│   │   ├── types.ts        # Type definitions
│   │   └── utils.ts        # Utility functions
│   ├── planka/             # Planka API client
│   │   ├── client.ts       # API client implementation
│   │   ├── types.ts        # Type definitions
│   │   └── utils.ts        # Utility functions
│   └── utils/              # General utilities
├── docker/                 # Docker configuration
├── .env                    # Environment variables
├── package.json            # Dependencies and scripts
└── tsconfig.json           # TypeScript configuration
```

## Development Setup

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Docker and Docker Compose
- Git

### Setting Up the Development Environment

1. **Clone the repository**:
   ```bash
   git clone https://github.com/bradrisse/kanban-mcp.git
   cd kanban-mcp
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   Copy the `.env.example` file to `.env` and modify as needed:
   ```bash
   cp .env.example .env
   ```

4. **Start Planka in development mode**:
   ```bash
   npm run up
   ```

5. **Run the MCP server in development mode**:
   ```bash
   npm run dev
   ```

### Development Workflow

1. **Make changes to the code**
2. **Test your changes**:
   - Run unit tests: `npm test`
   - Test with Cursor: Configure Cursor to use your local development server
3. **Build the project**:
   ```bash
   npm run build
   ```
4. **Build the Docker image**:
   ```bash
   npm run build-docker
   ```

## Adding New Features

### Adding a New Command

To add a new command to the MCP server:

1. **Define the command type**:
   Add the command to the `CommandType` enum in `src/mcp/types.ts`:
   ```typescript
   export enum CommandType {
     // ... existing commands
     NEW_COMMAND = 'new_command',
   }
   ```

2. **Create a handler for the command**:
   Create a new file in `src/mcp/handlers/` for your command:
   ```typescript
   // src/mcp/handlers/newCommand.ts
   import { HandlerFunction } from '../types';
   import { PlankaClient } from '../../planka/client';
   
   export const newCommandHandler: HandlerFunction = async (
     params: any,
     plankaClient: PlankaClient
   ) => {
     try {
       // Implement your command logic here
       const result = await plankaClient.someMethod(params);
       return {
         success: true,
         data: result,
       };
     } catch (error) {
       return {
         success: false,
         error: error.message,
       };
     }
   };
   ```

3. **Register the handler**:
   Add your handler to the handlers map in `src/mcp/handlers/index.ts`:
   ```typescript
   import { newCommandHandler } from './newCommand';
   
   export const handlers: Record<CommandType, HandlerFunction> = {
     // ... existing handlers
     [CommandType.NEW_COMMAND]: newCommandHandler,
   };
   ```

4. **Add Planka API client method** (if needed):
   If your command requires a new API call to Planka, add it to the `PlankaClient` class in `src/planka/client.ts`:
   ```typescript
   // src/planka/client.ts
   export class PlankaClient {
     // ... existing methods
     
     async someMethod(params: any): Promise<any> {
       const response = await this.api.post('/some/endpoint', params);
       return response.data;
     }
   }
   ```

5. **Update documentation**:
   Update the README and other documentation to reflect the new command.

### Extending the Planka API Client

If you need to add support for new Planka API endpoints:

1. **Add type definitions** (if needed):
   Add any new types to `src/planka/types.ts`.

2. **Add the API method** to the `PlankaClient` class in `src/planka/client.ts`:
   ```typescript
   async newApiMethod(params: NewParamsType): Promise<ResultType> {
     const response = await this.api.post('/api/endpoint', params);
     return response.data;
   }
   ```

## Testing

### Unit Tests

The project uses Jest for unit testing:

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run tests in watch mode
npm run test:watch
```

### Integration Tests

To test the integration with Planka:

1. Ensure Planka is running: `npm run up`
2. Run the integration tests: `npm run test:integration`

### Testing with Cursor

To test your changes with Cursor:

1. Build the Docker image: `npm run build-docker`
2. Configure Cursor to use your local Docker image
3. Test the functionality in Cursor with Claude

## Debugging

### Debugging the MCP Server

You can enable debug logging by setting the `DEBUG` environment variable:

```bash
DEBUG=kanban-mcp:* npm run dev
```

### Debugging Docker Issues

To debug issues with the Docker container:

```bash
# Build with debug output
npm run build-docker -- --progress=plain

# Run the container with interactive shell
docker run -it --rm mcp-kanban:latest /bin/sh

# View container logs
docker logs $(docker ps -a | grep mcp-kanban | awk '{print $1}')
```

## Contributing Guidelines

### Code Style

The project uses ESLint and Prettier for code formatting:

```bash
# Check code style
npm run lint

# Fix code style issues
npm run lint:fix
```

### Pull Request Process

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Run tests: `npm test`
5. Commit your changes: `git commit -m "Add your feature"`
6. Push to your fork: `git push origin feature/your-feature-name`
7. Create a pull request

### Commit Message Guidelines

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `style:` for code style changes
- `refactor:` for code refactoring
- `test:` for adding or modifying tests
- `chore:` for maintenance tasks

## Building and Deployment

### Building for Production

```bash
# Build TypeScript code
npm run build

# Build Docker image
npm run build-docker
```

### Deployment

The MCP server is designed to be deployed as a Docker container:

```bash
# Pull the image
docker pull bradrisse/kanban-mcp:latest

# Run the container
docker run -i --rm \
  -e PLANKA_BASE_URL=http://your-planka-url:3333 \
  -e PLANKA_AGENT_EMAIL=your-agent-email \
  -e PLANKA_AGENT_PASSWORD=your-agent-password \
  bradrisse/kanban-mcp:latest
```

## Advanced Topics

### Custom Planka Endpoints

If you need to use Planka API endpoints that aren't covered by the existing client:

1. Study the Planka API by examining the Planka source code
2. Add the necessary types to `src/planka/types.ts`
3. Implement the API call in `src/planka/client.ts`
4. Create a new MCP command handler that uses your API call

### Performance Optimization

To optimize the performance of the MCP server:

1. **Implement caching**:
   - Cache frequently accessed data like projects and boards
   - Use a TTL (time-to-live) strategy to refresh cache periodically

2. **Batch API requests**:
   - Combine multiple related API calls into a single request when possible
   - Use Promise.all for parallel requests

3. **Optimize Docker image**:
   - Use multi-stage builds to reduce image size
   - Only include production dependencies

### Security Considerations

When extending the MCP server, keep these security considerations in mind:

1. **Input validation**:
   - Validate all input parameters before passing them to the Planka API
   - Use TypeScript types to enforce parameter structure

2. **Authentication**:
   - Store credentials securely
   - Implement token refresh logic to handle expired sessions

3. **Error handling**:
   - Don't expose sensitive information in error messages
   - Log errors securely

## Troubleshooting Development Issues

### Common Issues

1. **TypeScript compilation errors**:
   - Check that your TypeScript version matches the project requirements
   - Ensure all dependencies are installed: `npm install`

2. **Docker build failures**:
   - Check Docker daemon is running
   - Ensure you have sufficient disk space
   - Try cleaning Docker cache: `docker system prune`

3. **API connection issues**:
   - Verify Planka is running and accessible
   - Check network configuration in Docker
   - Ensure environment variables are set correctly

For more detailed troubleshooting, see the [Troubleshooting](Troubleshooting) page. 