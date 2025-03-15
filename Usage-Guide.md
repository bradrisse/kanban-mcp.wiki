# Usage Guide

This guide explains how to use the Kanban MCP tools with Claude in Cursor to manage your Planka kanban board.

## Available Commands

The Kanban MCP provides several commands that Claude can use to interact with your Planka board:

### Project Management

- **List Projects**: View all available projects
- **Get Project**: Get details about a specific project
- **Create Project**: Create a new project

### Board Management

- **List Boards**: View all boards in a project
- **Get Board**: Get details about a specific board
- **Create Board**: Create a new board in a project

### List Management

- **List Lists**: View all lists in a board
- **Get List**: Get details about a specific list
- **Create List**: Create a new list in a board

### Card Management

- **List Cards**: View all cards in a list
- **Get Card**: Get details about a specific card
- **Create Card**: Create a new card in a list
- **Update Card**: Update an existing card
- **Move Card**: Move a card to a different list
- **Delete Card**: Delete a card

### Task Management

- **List Tasks**: View all tasks in a card
- **Create Task**: Create a new task in a card
- **Update Task**: Update an existing task
- **Delete Task**: Delete a task

### Comment Management

- **List Comments**: View all comments on a card
- **Create Comment**: Add a new comment to a card
- **Delete Comment**: Delete a comment

## Using Kanban MCP with Claude

Once you've set up Kanban MCP (see the [Installation Guide](Installation-Guide)), you can use it with Claude in Cursor. Here's how to use the various commands:

### Basic Workflow

1. **Start a conversation with Claude** in Cursor
2. **Ask Claude to perform kanban-related tasks** using natural language
3. Claude will use the appropriate Kanban MCP commands to fulfill your request

### Example Interactions

Here are some examples of how to interact with Claude to manage your kanban board:

#### Viewing Projects and Boards

```
You: Show me all my projects
Claude: [Lists all available projects]

You: What boards do I have in the "Development" project?
Claude: [Lists all boards in the Development project]

You: Show me the cards in the "To Do" list on the "Sprint 1" board
Claude: [Lists all cards in the To Do list]
```

#### Creating and Managing Cards

```
You: Create a new card titled "Implement login feature" in the "To Do" list
Claude: [Creates the card and confirms]

You: Add a description to the "Implement login feature" card: "Create a secure login system with email verification"
Claude: [Updates the card with the description]

You: Move the "Implement login feature" card to the "In Progress" list
Claude: [Moves the card and confirms]
```

#### Working with Tasks

```
You: Add tasks to the "Implement login feature" card:
1. Create login form
2. Implement authentication logic
3. Add email verification
Claude: [Creates the tasks and confirms]

You: Mark the "Create login form" task as complete
Claude: [Updates the task status and confirms]
```

#### Adding Comments

```
You: Add a comment to the "Implement login feature" card: "Let's use JWT for authentication"
Claude: [Adds the comment and confirms]
```

### Tips for Effective Use

1. **Be specific with your requests**:
   - Include the project, board, and list names when referring to cards
   - Use the exact names of cards, lists, and boards

2. **Use natural language**:
   - You don't need to use specific command syntax
   - Claude will interpret your intent and use the appropriate MCP commands

3. **Chain related actions**:
   - You can ask Claude to perform multiple related actions in a single request
   - Example: "Create a new card called 'Fix bugs' in the 'To Do' list and add three tasks: fix login bug, fix navigation bug, and fix form validation bug"

4. **Ask for help**:
   - If you're unsure about what commands are available, ask Claude for help
   - Example: "What kanban commands can you use?" or "How do I create a new card?"

## Advanced Usage

### Using Kanban MCP for Project Management

The Kanban MCP tools can be integrated into your development workflow:

1. **Sprint Planning**:
   - Create a new board for each sprint
   - Set up lists for "To Do", "In Progress", "Review", and "Done"
   - Create cards for all planned tasks with detailed descriptions

2. **Daily Stand-ups**:
   - Ask Claude to show you all cards in the "In Progress" list
   - Move cards between lists as work progresses
   - Add comments to cards to document progress or blockers

3. **Code Reviews**:
   - Create a dedicated list for "Ready for Review"
   - Move cards there when code is ready to be reviewed
   - Add comments with review feedback

4. **Retrospectives**:
   - Review completed cards in the "Done" list
   - Analyze how long cards spent in each list

### Integrating with Development Tasks

Claude can help you manage your development tasks using the Kanban MCP:

1. **Task Breakdown**:
   - Ask Claude to help break down a complex feature into smaller tasks
   - Create cards for each task with appropriate descriptions

2. **Progress Tracking**:
   - Ask Claude to summarize the current state of your board
   - Get insights into what's completed and what's still pending

3. **Documentation**:
   - Use card descriptions and comments to document implementation details
   - Ask Claude to summarize this documentation when needed

## Troubleshooting

If you encounter issues while using the Kanban MCP with Claude:

1. **Check the connection**:
   - Ensure the MCP server is running
   - Verify that Claude can connect to the MCP server

2. **Verify permissions**:
   - Make sure the agent user has access to the projects you're trying to manage

3. **Be specific**:
   - If Claude is having trouble understanding your request, try being more specific
   - Include full names and IDs when referring to projects, boards, lists, or cards

For more detailed troubleshooting, see the [Troubleshooting](Troubleshooting) page. 