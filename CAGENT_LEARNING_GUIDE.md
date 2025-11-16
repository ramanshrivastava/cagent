# Mini-Cagent Learning Guide
## Building a Multi-Agent AI Runtime from Scratch

**Based on cagent codebase analysis**

---

## Quick Reference

### What's in Cagent (Production)
- **Total Code**: ~20,000 lines of Go
- **Main Components**: 6 (CLI, Config Loader, Agent System, Runtime Engine, Tool System, Model Providers)
- **Tool Types**: 15+ built-in tools + MCP integration
- **Model Providers**: 5+ (OpenAI, Anthropic, Gemini, xAI, DMR)
- **Commands**: 12 CLI commands
- **Config Versions**: 3 (v0, v1, v2)

### What Your Mini Version Should Have
- **Target Size**: 3,000-5,000 lines of Go
- **Core Components**: 5 (CLI, Config, Agent, Runtime, Tools)
- **Basic Tools**: 5-7 (shell, filesystem, memory, think, transfer)
- **Model Providers**: 2 (OpenAI, Anthropic)
- **Commands**: 3 (run, exec, version)
- **Sessions**: Simple in-memory (no persistence initially)

---

## Architecture Overview

```
YAML Config File
         ↓
   CONFIG LOADER        (500-800 lines)
    ├─ Parse YAML
    ├─ Validate schema
    └─ Load env vars
         ↓
   TEAM BUILDER         (300-500 lines)
    ├─ Create agents
    ├─ Wire sub-agents
    └─ Initialize tools
         ↓
   SESSION              (400-600 lines)
    ├─ Message history
    ├─ Token tracking
    └─ Context management
         ↓
   RUNTIME ENGINE       (800-1,200 lines)
    ├─ Agentic loop
    ├─ LLM streaming
    ├─ Tool execution
    └─ Event emission
         ↓
   MODEL PROVIDERS      (600-1,000 lines)
    ├─ OpenAI adapter
    ├─ Anthropic adapter
    └─ Stream handling
         ↓
   TOOL SYSTEM          (800-1,200 lines)
    ├─ Built-in tools
    ├─ Tool handlers
    └─ Result formatting
         ↓
   Results
```

---

## Component Design Details

### 1. CLI LAYER (300-500 lines)

**Purpose**: Parse commands, validate flags, orchestrate execution

**Commands to implement**:
- `run <config.yaml>` - Interactive mode
- `exec <config.yaml> "prompt"` - Single execution
- `version` - Show version

**Key structures**:
```go
type RunFlags struct {
    AgentName     string  // -a, --agent
    EnvFile       string  // --env-from-file
    WorkingDir    string  // --working-dir
    MaxIterations int     // --max-iterations
    YoloMode      bool    // --yolo (auto-approve tools)
}
```

**Simplified implementation**:
- Use `cobra` for CLI framework (same as cagent)
- Basic flag parsing
- No telemetry/analytics initially
- Simple error handling

**Reference**: `/home/user/cagent/cmd/root/root.go` (~200 lines), `/home/user/cagent/cmd/root/run.go` (~200 lines)

---

### 2. CONFIG SYSTEM (500-800 lines)

**Purpose**: Load and validate agent configurations

**YAML structure to support**:
```yaml
version: "2"

agents:
  root:
    model: "gpt4"
    description: "Main assistant"
    instruction: |
      You are a helpful AI assistant.
    sub_agents: ["expert"]
    toolsets:
      - type: filesystem
      - type: shell
    max_iterations: 20

  expert:
    model: "claude"
    description: "Python expert"
    instruction: "You are a Python expert"

models:
  gpt4:
    provider: "openai"
    model: "gpt-4-turbo"
    temperature: 0.7
    max_tokens: 4000

  claude:
    provider: "anthropic"
    model: "claude-sonnet-4-0"
    max_tokens: 8000
```

**Key types**:
```go
type Config struct {
    Version string
    Agents  map[string]AgentConfig
    Models  map[string]ModelConfig
}

type AgentConfig struct {
    Model       string
    Description string
    Instruction string
    SubAgents   []string
    Toolsets    []ToolsetConfig
    MaxIterations int
}

type ModelConfig struct {
    Provider    string
    Model       string
    Temperature *float64
    MaxTokens   int
}

type ToolsetConfig struct {
    Type string
    // Tool-specific configs
}
```

**Simplified approach**:
- Use `gopkg.in/yaml.v3` for parsing
- Simple validation (required fields, model refs)
- No migration from v0/v1 initially
- Environment variable substitution: `${VAR_NAME}`

**Key functions**:
```go
func LoadConfig(path string) (*Config, error)
func ValidateConfig(cfg *Config) error
func SubstituteEnvVars(s string) string
```

**Reference**: `/home/user/cagent/pkg/config/config.go`, `/home/user/cagent/pkg/config/v2/types.go`

---

### 3. AGENT SYSTEM (400-600 lines)

**Purpose**: Represent agent capabilities and configuration

**Core structure**:
```go
type Agent struct {
    name          string
    description   string
    instruction   string
    model         ModelProvider
    tools         []Tool
    subAgents     []*Agent
    maxIterations int
}

func NewAgent(name string, opts ...AgentOption) *Agent
func (a *Agent) Name() string
func (a *Agent) Instruction() string
func (a *Agent) Model() ModelProvider
func (a *Agent) Tools(ctx context.Context) []Tool
func (a *Agent) SubAgents() []*Agent
func (a *Agent) GetSystemPrompt() string
```

**Team structure**:
```go
type Team struct {
    agents map[string]*Agent
}

func NewTeam() *Team
func (t *Team) AddAgent(agent *Agent)
func (t *Team) GetAgent(name string) (*Agent, error)
func (t *Team) RootAgent() *Agent
```

**System prompt generation**:
```go
func (a *Agent) GetSystemPrompt() string {
    prompt := a.instruction

    // Add date if configured
    prompt += fmt.Sprintf("\nCurrent date: %s", time.Now().Format("2006-01-02"))

    // Add sub-agent roster if multi-agent
    if len(a.subAgents) > 0 {
        prompt += "\n\nYou can delegate tasks to:\n"
        for _, sub := range a.subAgents {
            prompt += fmt.Sprintf("- %s: %s\n", sub.name, sub.description)
        }
    }

    return prompt
}
```

**Simplified approach**:
- No toolset lifecycle management initially (no Start/Stop)
- Single model per agent (no load balancing)
- No parent tracking initially
- No warnings/validation at agent level

**Reference**: `/home/user/cagent/pkg/agent/agent.go` (~200 lines)

---

### 4. SESSION MANAGEMENT (400-600 lines)

**Purpose**: Manage conversation state and history

**Core structure**:
```go
type Session struct {
    ID           string
    Messages     []Message
    ToolApproved bool  // YOLO mode
    InputTokens  int
    OutputTokens int
}

type Message struct {
    Role      MessageRole  // system, user, assistant, tool
    Content   string
    ToolCalls []ToolCall
    ToolCallID string
}

type MessageRole string

const (
    RoleSystem    MessageRole = "system"
    RoleUser      MessageRole = "user"
    RoleAssistant MessageRole = "assistant"
    RoleTool      MessageRole = "tool"
)

type ToolCall struct {
    ID       string
    Type     string  // "function"
    Function FunctionCall
}

type FunctionCall struct {
    Name      string
    Arguments string  // JSON string
}
```

**Key functions**:
```go
func NewSession() *Session
func (s *Session) AddMessage(msg Message)
func (s *Session) GetMessages() []Message
func (s *Session) AddToolCall(tc ToolCall)
func (s *Session) AddToolResponse(callID, output string)
func (s *Session) UpdateTokens(input, output int)
```

**Simplified approach**:
- No persistence (in-memory only)
- No session compaction/summarization initially
- No sub-sessions (task transfer returns simple string)
- No token limit checking
- No session title generation

**Reference**: `/home/user/cagent/pkg/session/session.go` (~400 lines), `/home/user/cagent/pkg/chat/chat.go` (~200 lines)

---

### 5. RUNTIME ENGINE (800-1,200 lines)

**Purpose**: Core agentic loop - the heart of the system

**Main interface**:
```go
type Runtime interface {
    Run(ctx context.Context, sess *Session, userMsg string) error
}

type LocalRuntime struct {
    team          *Team
    currentAgent  *Agent
    toolHandlers  map[string]ToolHandler
}

func NewRuntime(team *Team) *Runtime
```

**The Agentic Loop** (simplified):
```go
func (r *LocalRuntime) Run(ctx context.Context, sess *Session, userMsg string) error {
    // 1. Add user message
    sess.AddMessage(Message{Role: RoleUser, Content: userMsg})

    agent := r.currentAgent
    maxIter := agent.MaxIterations()
    if maxIter == 0 {
        maxIter = 20
    }

    // 2. Agentic loop
    for iteration := 0; iteration < maxIter; iteration++ {
        // 3. Build messages with system prompt
        messages := r.buildMessages(sess, agent)

        // 4. Call LLM
        response, err := agent.Model().CreateChatCompletion(ctx, messages, agent.Tools(ctx))
        if err != nil {
            return err
        }

        // 5. Add assistant response
        sess.AddMessage(Message{
            Role:      RoleAssistant,
            Content:   response.Content,
            ToolCalls: response.ToolCalls,
        })

        // 6. Print response
        if response.Content != "" {
            fmt.Println(response.Content)
        }

        // 7. If no tool calls, we're done
        if len(response.ToolCalls) == 0 {
            break
        }

        // 8. Execute tool calls
        for _, tc := range response.ToolCalls {
            result, err := r.executeTool(ctx, sess, tc)
            if err != nil {
                result = fmt.Sprintf("Error: %v", err)
            }

            sess.AddToolResponse(tc.ID, result)
            fmt.Printf("[Tool: %s] %s\n", tc.Function.Name, result)
        }

        // 9. Continue loop with tool results
    }

    return nil
}
```

**Helper functions**:
```go
func (r *LocalRuntime) buildMessages(sess *Session, agent *Agent) []Message {
    messages := []Message{
        {Role: RoleSystem, Content: agent.GetSystemPrompt()},
    }
    messages = append(messages, sess.GetMessages()...)
    return messages
}

func (r *LocalRuntime) executeTool(ctx context.Context, sess *Session, tc ToolCall) (string, error) {
    handler, exists := r.toolHandlers[tc.Function.Name]
    if !exists {
        return "", fmt.Errorf("unknown tool: %s", tc.Function.Name)
    }

    result, err := handler(ctx, tc)
    if err != nil {
        return "", err
    }

    return result.Output, nil
}
```

**Simplified approach**:
- No streaming initially (blocking calls)
- No event system (direct stdout printing)
- Simple tool execution (no approval flow unless YOLO flag)
- No context limit checking
- No session compaction
- Task transfer returns string (no sub-sessions)

**For Phase 2: Add streaming**:
```go
func (r *LocalRuntime) RunStream(ctx context.Context, sess *Session, userMsg string) <-chan Event {
    events := make(chan Event)
    go func() {
        // Emit events instead of printing
        events <- TextEvent{Content: response.Content}
        events <- ToolCallEvent{Call: tc}
        close(events)
    }()
    return events
}
```

**Reference**: `/home/user/cagent/pkg/runtime/runtime.go` (~1,500 lines - but includes streaming, events, compaction)

---

### 6. MODEL PROVIDER SYSTEM (600-1,000 lines)

**Purpose**: Abstract different LLM APIs behind common interface

**Provider interface**:
```go
type ModelProvider interface {
    CreateChatCompletion(
        ctx context.Context,
        messages []Message,
        tools []Tool,
    ) (*CompletionResponse, error)
}

type CompletionResponse struct {
    Content   string
    ToolCalls []ToolCall
    Usage     TokenUsage
}

type TokenUsage struct {
    InputTokens  int
    OutputTokens int
}
```

**OpenAI implementation**:
```go
type OpenAIProvider struct {
    client      *openai.Client
    model       string
    temperature float64
    maxTokens   int
}

func NewOpenAIProvider(cfg ModelConfig) (*OpenAIProvider, error) {
    apiKey := os.Getenv("OPENAI_API_KEY")
    client := openai.NewClient(apiKey)

    return &OpenAIProvider{
        client:      client,
        model:       cfg.Model,
        temperature: *cfg.Temperature,
        maxTokens:   cfg.MaxTokens,
    }, nil
}

func (p *OpenAIProvider) CreateChatCompletion(
    ctx context.Context,
    messages []Message,
    tools []Tool,
) (*CompletionResponse, error) {
    // Convert our Message type to openai.ChatCompletionMessage
    oaiMessages := convertMessages(messages)

    // Convert our Tool type to openai.Tool
    oaiTools := convertTools(tools)

    resp, err := p.client.CreateChatCompletion(ctx, openai.ChatCompletionRequest{
        Model:       p.model,
        Messages:    oaiMessages,
        Tools:       oaiTools,
        Temperature: p.temperature,
        MaxTokens:   p.maxTokens,
    })
    if err != nil {
        return nil, err
    }

    // Convert response back
    return &CompletionResponse{
        Content:   resp.Choices[0].Message.Content,
        ToolCalls: convertToolCalls(resp.Choices[0].Message.ToolCalls),
        Usage: TokenUsage{
            InputTokens:  resp.Usage.PromptTokens,
            OutputTokens: resp.Usage.CompletionTokens,
        },
    }, nil
}
```

**Anthropic implementation**:
```go
type AnthropicProvider struct {
    client      *anthropic.Client
    model       string
    maxTokens   int
}

func (p *AnthropicProvider) CreateChatCompletion(
    ctx context.Context,
    messages []Message,
    tools []Tool,
) (*CompletionResponse, error) {
    // Anthropic uses system param separately
    systemPrompt := ""
    userMessages := []anthropic.Message{}

    for _, msg := range messages {
        if msg.Role == RoleSystem {
            systemPrompt = msg.Content
        } else {
            userMessages = append(userMessages, convertMessage(msg))
        }
    }

    resp, err := p.client.Messages.New(ctx, anthropic.MessageNewParams{
        Model:     p.model,
        System:    systemPrompt,
        Messages:  userMessages,
        Tools:     convertTools(tools),
        MaxTokens: p.maxTokens,
    })
    if err != nil {
        return nil, err
    }

    // Extract content and tool calls
    content := ""
    toolCalls := []ToolCall{}

    for _, block := range resp.Content {
        if block.Type == "text" {
            content += block.Text
        } else if block.Type == "tool_use" {
            toolCalls = append(toolCalls, ToolCall{
                ID:   block.ID,
                Type: "function",
                Function: FunctionCall{
                    Name:      block.Name,
                    Arguments: string(block.Input),
                },
            })
        }
    }

    return &CompletionResponse{
        Content:   content,
        ToolCalls: toolCalls,
        Usage: TokenUsage{
            InputTokens:  resp.Usage.InputTokens,
            OutputTokens: resp.Usage.OutputTokens,
        },
    }, nil
}
```

**Provider factory**:
```go
func NewProvider(cfg ModelConfig) (ModelProvider, error) {
    switch cfg.Provider {
    case "openai":
        return NewOpenAIProvider(cfg)
    case "anthropic":
        return NewAnthropicProvider(cfg)
    default:
        return nil, fmt.Errorf("unknown provider: %s", cfg.Provider)
    }
}
```

**Simplified approach**:
- No streaming initially
- Two providers only (OpenAI, Anthropic)
- Use official SDK clients (`sashabaranov/go-openai`, `anthropics/anthropic-sdk-go`)
- No custom base URLs
- No rate limiting
- No retry logic

**Reference**: `/home/user/cagent/pkg/model/provider/` subdirectories

---

### 7. TOOL SYSTEM (800-1,200 lines)

**Purpose**: Provide capabilities to agents

**Tool abstraction**:
```go
type Tool struct {
    Name        string
    Description string
    Parameters  ToolParameters
    Handler     ToolHandler
}

type ToolParameters struct {
    Type       string
    Properties map[string]PropertySchema
    Required   []string
}

type PropertySchema struct {
    Type        string
    Description string
    Enum        []string
}

type ToolHandler func(ctx context.Context, tc ToolCall) (*ToolResult, error)

type ToolResult struct {
    Output string
}
```

**Built-in tools to implement**:

#### 7.1 Shell Tool
```go
type ShellTool struct{}

func (t *ShellTool) Spec() Tool {
    return Tool{
        Name:        "shell",
        Description: "Execute shell commands",
        Parameters: ToolParameters{
            Type: "object",
            Properties: map[string]PropertySchema{
                "command": {
                    Type:        "string",
                    Description: "Shell command to execute",
                },
            },
            Required: []string{"command"},
        },
        Handler: t.Execute,
    }
}

func (t *ShellTool) Execute(ctx context.Context, tc ToolCall) (*ToolResult, error) {
    var args struct {
        Command string `json:"command"`
    }
    json.Unmarshal([]byte(tc.Function.Arguments), &args)

    cmd := exec.CommandContext(ctx, "sh", "-c", args.Command)
    output, err := cmd.CombinedOutput()
    if err != nil {
        return &ToolResult{
            Output: fmt.Sprintf("Error: %v\nOutput: %s", err, output),
        }, nil
    }

    return &ToolResult{Output: string(output)}, nil
}
```

#### 7.2 Filesystem Tool
```go
type FilesystemTool struct {
    allowedDirs []string
}

// Provides: read_file, write_file, list_directory

func (t *FilesystemTool) ReadFile(ctx context.Context, tc ToolCall) (*ToolResult, error) {
    var args struct {
        Path string `json:"path"`
    }
    json.Unmarshal([]byte(tc.Function.Arguments), &args)

    // Security: check allowed directories
    if !t.isAllowed(args.Path) {
        return nil, fmt.Errorf("access denied: %s", args.Path)
    }

    content, err := os.ReadFile(args.Path)
    if err != nil {
        return nil, err
    }

    return &ToolResult{Output: string(content)}, nil
}
```

#### 7.3 Think Tool
```go
type ThinkTool struct{}

func (t *ThinkTool) Execute(ctx context.Context, tc ToolCall) (*ToolResult, error) {
    var args struct {
        Thoughts string `json:"thoughts"`
    }
    json.Unmarshal([]byte(tc.Function.Arguments), &args)

    // Just acknowledge - this is for agent to organize thoughts
    return &ToolResult{
        Output: "Thoughts recorded. Continue with your task.",
    }, nil
}
```

#### 7.4 Transfer Task Tool (Multi-Agent)
```go
type TransferTaskTool struct {
    runtime *LocalRuntime
}

func (t *TransferTaskTool) Execute(ctx context.Context, tc ToolCall) (*ToolResult, error) {
    var args struct {
        AgentName string `json:"agent_name"`
        Task      string `json:"task"`
    }
    json.Unmarshal([]byte(tc.Function.Arguments), &args)

    // Get sub-agent
    subAgent, err := t.runtime.team.GetAgent(args.AgentName)
    if err != nil {
        return nil, err
    }

    // Switch to sub-agent
    previousAgent := t.runtime.currentAgent
    t.runtime.currentAgent = subAgent
    defer func() { t.runtime.currentAgent = previousAgent }()

    // Create new session for sub-agent
    subSession := NewSession()

    // Run sub-agent with task
    err = t.runtime.Run(ctx, subSession, args.Task)
    if err != nil {
        return nil, err
    }

    // Get sub-agent's final response
    messages := subSession.GetMessages()
    var finalResponse string
    for i := len(messages) - 1; i >= 0; i-- {
        if messages[i].Role == RoleAssistant && messages[i].Content != "" {
            finalResponse = messages[i].Content
            break
        }
    }

    return &ToolResult{Output: finalResponse}, nil
}
```

#### 7.5 Memory Tool (Optional)
```go
type MemoryTool struct {
    store map[string]string  // In-memory for MVP
}

// Provides: store_memory, recall_memory, list_memories
```

**Tool registration**:
```go
func (r *LocalRuntime) registerTools(agent *Agent) {
    r.toolHandlers = make(map[string]ToolHandler)

    for _, tool := range agent.Tools(context.Background()) {
        r.toolHandlers[tool.Name] = tool.Handler
    }
}
```

**Simplified approach**:
- No MCP integration initially (Phase 2+)
- No code mode (multi-tool execution)
- No OAuth/elicitation
- Simple in-memory storage for memory tool
- Basic security (allowed directories only)

**Reference**: `/home/user/cagent/pkg/tools/builtin/` subdirectories

---

### 8. TEAM LOADER (300-500 lines)

**Purpose**: Build agent team from config

```go
type TeamLoader struct {
    config *Config
}

func LoadTeam(configPath string) (*Team, error) {
    // 1. Load YAML
    cfg, err := LoadConfig(configPath)
    if err != nil {
        return nil, err
    }

    // 2. Validate
    if err := ValidateConfig(cfg); err != nil {
        return nil, err
    }

    // 3. Create team
    loader := &TeamLoader{config: cfg}
    return loader.Build()
}

func (l *TeamLoader) Build() (*Team, error) {
    team := NewTeam()
    agents := make(map[string]*Agent)

    // 4. Create all agents first
    for name, agentCfg := range l.config.Agents {
        agent, err := l.buildAgent(name, agentCfg)
        if err != nil {
            return nil, err
        }
        agents[name] = agent
        team.AddAgent(agent)
    }

    // 5. Wire sub-agent relationships
    for name, agentCfg := range l.config.Agents {
        agent := agents[name]
        for _, subName := range agentCfg.SubAgents {
            subAgent, exists := agents[subName]
            if !exists {
                return nil, fmt.Errorf("sub-agent not found: %s", subName)
            }
            agent.AddSubAgent(subAgent)
        }
    }

    return team, nil
}

func (l *TeamLoader) buildAgent(name string, cfg AgentConfig) (*Agent, error) {
    // Get model config
    modelCfg, exists := l.config.Models[cfg.Model]
    if !exists {
        return nil, fmt.Errorf("model not found: %s", cfg.Model)
    }

    // Create model provider
    provider, err := NewProvider(modelCfg)
    if err != nil {
        return nil, err
    }

    // Create tools
    tools, err := l.buildTools(cfg.Toolsets)
    if err != nil {
        return nil, err
    }

    // Create agent
    return NewAgent(name,
        WithDescription(cfg.Description),
        WithInstruction(cfg.Instruction),
        WithModel(provider),
        WithTools(tools),
        WithMaxIterations(cfg.MaxIterations),
    ), nil
}

func (l *TeamLoader) buildTools(toolsetCfgs []ToolsetConfig) ([]Tool, error) {
    var tools []Tool

    for _, tsCfg := range toolsetCfgs {
        switch tsCfg.Type {
        case "shell":
            tools = append(tools, (&ShellTool{}).Spec())
        case "filesystem":
            tools = append(tools, (&FilesystemTool{}).AllTools()...)
        case "think":
            tools = append(tools, (&ThinkTool{}).Spec())
        // ... other tools
        default:
            return nil, fmt.Errorf("unknown toolset: %s", tsCfg.Type)
        }
    }

    return tools, nil
}
```

**Reference**: `/home/user/cagent/pkg/teamloader/teamloader.go`

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1, ~1,500 lines)

**Goal**: Load config, create single agent, call LLM

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 1.1 | Project setup + CLI skeleton | 200 | Cobra, project structure |
| 1.2 | Config parsing (YAML → structs) | 300 | YAML parsing, validation |
| 1.3 | Agent & Team abstractions | 250 | Domain modeling |
| 1.4 | OpenAI provider integration | 300 | API integration, adapters |
| 1.5 | Session & message types | 250 | State management |
| 1.6 | Basic runtime (no tools) | 200 | Agentic loop basics |

**Test**: `cagent run config.yaml` → Single LLM call and response

---

### Phase 2: Tool System (Week 2, +1,000 lines)

**Goal**: Agents can execute tools

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 2.1 | Tool abstraction & registration | 200 | Interface design |
| 2.2 | Shell tool | 150 | Command execution |
| 2.3 | Filesystem tools (read/write/list) | 300 | File I/O, security |
| 2.4 | Runtime tool execution | 200 | Tool call loop |
| 2.5 | Think tool | 50 | Meta-cognitive tools |
| 2.6 | Error handling | 100 | Robustness |

**Test**: Agent can read files, execute commands, think

---

### Phase 3: Multi-Agent (Week 3, +800 lines)

**Goal**: Agents can delegate to sub-agents

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 3.1 | Sub-agent wiring in Team | 150 | Graph structures |
| 3.2 | Transfer task tool | 250 | Recursive execution |
| 3.3 | Sub-agent context in prompts | 150 | Prompt engineering |
| 3.4 | Multi-agent config examples | 100 | Config design |
| 3.5 | Agent switching logic | 150 | State management |

**Test**: Root agent delegates Python task to expert

---

### Phase 4: Advanced Runtime (Week 4, +700 lines)

**Goal**: Production-ready features

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 4.1 | Streaming responses | 250 | Channels, goroutines |
| 4.2 | Event system | 200 | Observer pattern |
| 4.3 | Tool approval flow (--yolo flag) | 150 | Interactive CLI |
| 4.4 | Max iterations safety | 100 | Resource limits |

**Test**: Stream agent responses, approve dangerous tools

---

### Phase 5: Polish (Week 5, +500 lines)

**Goal**: Usability improvements

| Commit | Feature | Lines | Learning Focus |
|--------|---------|-------|----------------|
| 5.1 | Anthropic provider | 300 | Multi-provider |
| 5.2 | Token tracking & cost | 100 | Metrics |
| 5.3 | Better error messages | 100 | UX |

**Test**: Use Claude, track costs

---

### Phase 6: Extensions (Phase 2+)

Features to add later:
- Session persistence (SQLite)
- Session compaction/summarization
- Memory tool with SQLite
- MCP integration (stdio)
- Code mode (multi-tool execution)
- TUI (Bubble Tea)
- Remote runtime (API mode)
- Additional providers (Gemini, etc.)

---

## File Organization

```
mini-cagent/
├── README.md
├── LEARNING_GUIDE.md (this file)
├── docs/
│   ├── adrs/                    # Architecture Decision Records
│   │   ├── 001-why-go.md
│   │   ├── 002-config-format.md
│   │   ├── 003-tool-interface.md
│   │   └── ...
│   ├── comparisons/             # Mini vs Real cagent
│   │   ├── runtime-comparison.md
│   │   └── tool-system-comparison.md
│   ├── checkpoints/             # Learning checkpoints
│   │   ├── phase1-checkpoint.md
│   │   └── ...
│   └── references/
│       ├── cagent-architecture.md
│       └── helpful-resources.md
├── cmd/
│   └── cagent/
│       └── main.go              # Entry point
├── internal/
│   ├── cli/
│   │   ├── run.go               # Run command
│   │   ├── exec.go              # Exec command
│   │   └── version.go
│   ├── config/
│   │   ├── config.go            # YAML parsing
│   │   ├── validation.go
│   │   └── types.go
│   ├── agent/
│   │   ├── agent.go             # Agent abstraction
│   │   ├── team.go              # Team management
│   │   └── options.go
│   ├── session/
│   │   ├── session.go           # Conversation state
│   │   └── message.go
│   ├── runtime/
│   │   ├── runtime.go           # Agentic loop
│   │   ├── event.go             # Event system (Phase 4)
│   │   └── stream.go            # Streaming (Phase 4)
│   ├── provider/
│   │   ├── provider.go          # Interface
│   │   ├── openai.go
│   │   └── anthropic.go
│   ├── tools/
│   │   ├── tool.go              # Tool abstraction
│   │   ├── shell.go
│   │   ├── filesystem.go
│   │   ├── think.go
│   │   ├── transfer.go
│   │   └── memory.go
│   └── teamloader/
│       └── loader.go
├── examples/
│   ├── basic.yaml
│   ├── multi-agent.yaml
│   └── python-expert.yaml
└── go.mod
```

---

## Key Design Decisions

### 1. Why Go?
- **Pro**: Excellent for CLI tools, fast compilation, great concurrency
- **Pro**: Strong typing helps with complex message/tool structures
- **Pro**: Rich ecosystem for AI SDKs
- **Con**: More verbose than Python

### 2. Config Format: YAML
- **Pro**: Human-readable, supports comments
- **Pro**: Industry standard for config
- **Con**: Indentation-sensitive

### 3. Tool Interface Design
- **Pro**: JSON Schema for parameters (LLM-friendly)
- **Pro**: Handler functions are flexible
- **Con**: Manual schema creation (no auto-generation initially)

### 4. Streaming vs Blocking
- **Phase 1**: Blocking (simpler)
- **Phase 4**: Streaming (better UX)

### 5. Session Storage
- **Phase 1**: In-memory
- **Phase 6**: SQLite persistence

---

## Architecture Decision Record Template

```markdown
# ADR-XXX: [Decision Title]

**Status**: Accepted
**Date**: 2025-01-XX
**Commit**: [hash]
**Cagent Reference**: [file:line]

## Context
What problem are we solving?

## Decision
What approach did we choose?

### Code Example
```go
// Implementation
```

## Rationale

### Why This Approach?
1. Reason 1
2. Reason 2

### Alternatives Considered
- **Alternative A**: [why rejected]
- **Alternative B**: [why rejected]

## Cagent Comparison

### What Cagent Does
[Explanation + `/home/user/cagent/pkg/...` references]

### What We're Doing Differently
[Simplifications + rationale]

## Trade-offs

### Benefits
✅ Benefit 1
✅ Benefit 2

### Limitations
❌ Limitation 1
❌ Limitation 2

## Learning Outcomes
After this commit, you should understand:
1. Concept 1
2. Concept 2

## References
- Cagent: `/home/user/cagent/...`
- Go docs: https://...
- Related ADRs: ADR-XXX

## Exercises
1. Exercise 1
2. Exercise 2
```

---

## Learning Checkpoint Template

```markdown
# Phase X Checkpoint: [Phase Name]

## Self-Assessment Quiz

### Conceptual Understanding
1. **Q**: Why did we choose [design decision]?
   - **A**: [expected answer]
   - **Ref**: ADR-XXX

### Code Comprehension
1. **Q**: What does this code do?
   ```go
   [code snippet]
   ```
   - **A**: [explanation]

## Hands-On Exercises

### Exercise 1: Extend the Feature
- **Task**: Add support for [new feature]
- **Difficulty**: ⭐⭐☆☆☆
- **Time**: 30 min
- **Goal**: Understand [concept]

### Exercise 2: Debug the Code
- **Task**: Find and fix the bug in [component]
- **Bug**: [what breaks]

## Comparative Analysis

### Mini-Cagent vs Real Cagent

| Aspect | Mini | Real | Why Different? |
|--------|------|------|----------------|
| LOC | 1500 | 20000 | We skip MCP, persistence |
| Features | Basic | Full | Learning focus |

## Next Steps

Before Phase X+1, ensure you can:
- [ ] Explain [concept] to someone
- [ ] Modify code to add [feature]
- [ ] Read equivalent cagent code

## Performance Notes
- Bottleneck: [where is it slow]
- Cagent's solution: [optimization]
```

---

## Testing Strategy

### Unit Tests
```go
// Example: Session tests
func TestSession_AddMessage(t *testing.T) {
    sess := NewSession()
    sess.AddMessage(Message{Role: RoleUser, Content: "Hello"})

    assert.Equal(t, 1, len(sess.Messages))
    assert.Equal(t, "Hello", sess.Messages[0].Content)
}
```

### Integration Tests
```yaml
# Test config
agents:
  test:
    model: "gpt4"
    instruction: "You are a test assistant"
    toolsets:
      - type: shell
```

```go
func TestRuntime_ExecuteShellTool(t *testing.T) {
    team, _ := LoadTeam("test.yaml")
    runtime := NewRuntime(team)
    sess := NewSession()

    err := runtime.Run(context.Background(), sess, "Run 'echo hello'")

    assert.NoError(t, err)
    // Verify output contains "hello"
}
```

### E2E Tests
```bash
# Test scripts
./bin/mini-cagent run examples/basic.yaml
# Verify output
```

---

## Common Pitfalls

### 1. Tool Call Parsing
**Pitfall**: LLM may return malformed JSON in arguments

**Solution**:
```go
var args MyArgs
if err := json.Unmarshal([]byte(tc.Function.Arguments), &args); err != nil {
    return &ToolResult{Output: fmt.Sprintf("Invalid arguments: %v", err)}, nil
}
```

### 2. Infinite Loops
**Pitfall**: Agent keeps calling tools without progress

**Solution**: Max iterations limit
```go
if iteration >= maxIterations {
    return fmt.Errorf("max iterations reached")
}
```

### 3. Message Format Mismatches
**Pitfall**: OpenAI vs Anthropic message formats differ

**Solution**: Clear conversion functions
```go
func convertToOpenAI(msg Message) openai.ChatCompletionMessage
func convertToAnthropic(msg Message) anthropic.MessageParam
```

### 4. Tool Response Ordering
**Pitfall**: Tool responses must match tool call IDs

**Solution**: Always use `ToolCallID` field

### 5. Context Overflow
**Pitfall**: Long conversations exceed token limits

**Solution**: Phase 6 - Session compaction

---

## Comparison: Mini-Cagent vs CPython Architecture

| Component | CPython | Mini-Cagent | Purpose |
|-----------|---------|-------------|---------|
| Tokenizer | Lexical analysis | Config parser | Input processing |
| Parser | Syntax → AST | YAML → structs | Structure validation |
| Compiler | AST → bytecode | Team builder | Execution setup |
| Bytecode | Instruction stream | Message list | State representation |
| Eval Loop | Execute bytecode | Runtime.Run() | Core execution |
| Builtins | print, len, etc. | Shell, filesystem | Core tools |
| Modules | import system | Toolsets | Extensibility |
| C API | Extension interface | Tool interface | External capabilities |

---

## Resources & References

### Cagent Source Files
- **Runtime**: `/home/user/cagent/pkg/runtime/runtime.go`
- **Agent**: `/home/user/cagent/pkg/agent/agent.go`
- **Config**: `/home/user/cagent/pkg/config/v2/types.go`
- **Tools**: `/home/user/cagent/pkg/tools/builtin/`
- **Providers**: `/home/user/cagent/pkg/model/provider/`

### Go Libraries
- **CLI**: `github.com/spf13/cobra`
- **YAML**: `gopkg.in/yaml.v3`
- **OpenAI**: `github.com/sashabaranov/go-openai`
- **Anthropic**: `github.com/anthropics/anthropic-sdk-go`

### Learning Resources
- [Go by Example](https://gobyexample.com/)
- [Agentic AI Patterns](https://www.anthropic.com/research/building-effective-agents)
- [LLM Tool Calling](https://platform.openai.com/docs/guides/function-calling)

---

## Success Criteria

After completing this guide, you should be able to:

✅ Explain the agentic loop architecture
✅ Implement a new tool from scratch
✅ Add a new model provider
✅ Debug multi-agent delegation issues
✅ Design agent configurations for different use cases
✅ Understand trade-offs in runtime design
✅ Read and contribute to the real cagent codebase

---

## Next Steps

1. **Set up development environment**
   ```bash
   mkdir mini-cagent
   cd mini-cagent
   go mod init github.com/yourusername/mini-cagent
   ```

2. **Start with Phase 1, Commit 1.1**
   - Create ADR-001: Why Go?
   - Set up project structure
   - Initialize Cobra CLI

3. **Follow the roadmap**
   - One commit at a time
   - Write ADRs for major decisions
   - Complete checkpoints before advancing

4. **Share your progress**
   - Document learnings
   - Contribute back to cagent if you find improvements

---

**Happy Building!** 🚀

This guide is a living document. As you learn, update it with your insights.
