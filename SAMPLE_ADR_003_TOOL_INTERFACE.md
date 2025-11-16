# ADR-003: Tool Interface Design

**Status**: Accepted
**Date**: 2025-01-16
**Commit**: [To be filled when implemented]
**Cagent Reference**: `/home/user/cagent/pkg/tools/tools.go`
**Phase**: 2.1

## Context

We need to design an interface for tools that agents can use. Tools are external capabilities like running shell commands, reading files, or making HTTP requests.

### Requirements

1. **LLM-friendly**: Must provide JSON schemas that LLMs understand
2. **Type-safe**: Go should help us catch errors at compile time
3. **Extensible**: Easy to add new tools without modifying runtime
4. **Testable**: Tools should be independently testable
5. **Simple**: Complexity should be hidden from tool implementers

### Constraints

- Must work with both OpenAI and Anthropic function calling formats
- Need to support structured parameters (JSON Schema)
- Need clean error handling
- Must be simple enough for learning purposes

## Decision

We will use the following tool interface design:

### Code Example

```go
package tools

import (
    "context"
)

// Tool represents a capability available to an agent
type Tool struct {
    Name        string          // Unique identifier (e.g., "read_file")
    Description string          // LLM-friendly description
    Parameters  ToolParameters  // JSON Schema for parameters
    Handler     ToolHandler     // Execution function
}

// ToolParameters defines the schema for tool input
type ToolParameters struct {
    Type       string                      // Always "object"
    Properties map[string]PropertySchema   // Parameter definitions
    Required   []string                    // Required parameter names
}

// PropertySchema defines a single parameter
type PropertySchema struct {
    Type        string   // "string", "number", "boolean", "array", "object"
    Description string   // LLM-friendly description
    Enum        []string // Optional: allowed values
}

// ToolHandler is the function signature for tool execution
type ToolHandler func(ctx context.Context, call ToolCall) (*ToolResult, error)

// ToolCall represents a request to execute a tool
type ToolCall struct {
    ID       string        // Unique call ID (from LLM)
    Type     string        // "function"
    Function FunctionCall  // Function details
}

// FunctionCall contains the function name and arguments
type FunctionCall struct {
    Name      string  // Tool name
    Arguments string  // JSON string of parameters
}

// ToolResult is the output of a tool execution
type ToolResult struct {
    Output string  // Result to send back to agent
}
```

### Example Tool Implementation

```go
package builtin

import (
    "context"
    "encoding/json"
    "os"

    "github.com/yourusername/mini-cagent/internal/tools"
)

// ShellTool provides shell command execution
type ShellTool struct{}

// Spec returns the tool specification
func (t *ShellTool) Spec() tools.Tool {
    return tools.Tool{
        Name: "shell",
        Description: "Execute shell commands. Use this to run commands, install packages, or perform system operations.",
        Parameters: tools.ToolParameters{
            Type: "object",
            Properties: map[string]tools.PropertySchema{
                "command": {
                    Type:        "string",
                    Description: "The shell command to execute",
                },
            },
            Required: []string{"command"},
        },
        Handler: t.Execute,
    }
}

// Execute runs the tool
func (t *ShellTool) Execute(ctx context.Context, call tools.ToolCall) (*tools.ToolResult, error) {
    // Parse arguments
    var args struct {
        Command string `json:"command"`
    }
    if err := json.Unmarshal([]byte(call.Function.Arguments), &args); err != nil {
        return nil, err
    }

    // Execute command
    cmd := exec.CommandContext(ctx, "sh", "-c", args.Command)
    output, err := cmd.CombinedOutput()

    // Return result (even if error - let agent see it)
    result := string(output)
    if err != nil {
        result = fmt.Sprintf("Error: %v\nOutput: %s", err, output)
    }

    return &tools.ToolResult{Output: result}, nil
}
```

### Registration Pattern

```go
// In runtime initialization
func (r *Runtime) registerTools(agent *Agent) {
    r.toolHandlers = make(map[string]tools.ToolHandler)

    for _, tool := range agent.Tools(context.Background()) {
        r.toolHandlers[tool.Name] = tool.Handler
    }
}

// In runtime execution
func (r *Runtime) executeTool(ctx context.Context, call tools.ToolCall) (*tools.ToolResult, error) {
    handler, exists := r.toolHandlers[call.Function.Name]
    if !exists {
        return nil, fmt.Errorf("unknown tool: %s", call.Function.Name)
    }

    return handler(ctx, call)
}
```

## Rationale

### Why This Approach?

**Reason 1: Clean Separation of Concerns**
- Tool definition (`Spec()`) separate from implementation (`Execute()`)
- Runtime doesn't need to know about tool internals
- Easy to test tools in isolation

**Reason 2: Type Safety with Flexibility**
- Strongly typed in Go code
- JSON Schema for LLM communication
- `interface{}` avoided where possible

**Reason 3: Error Handling Philosophy**
- Errors returned to agent, not propagated
- Agent can see and react to tool failures
- Matches agentic loop pattern

**Reason 4: Extensibility**
- New tools just implement `Spec()` and `Execute()`
- No changes to runtime needed
- Can group tools into toolsets

### Alternatives Considered

**Alternative A: Reflection-Based Schema Generation**
```go
type ReadFileArgs struct {
    Path string `json:"path" description:"File path to read"`
}

// Auto-generate schema from struct tags
tool := NewTool("read_file", ReadFileArgs{}, handler)
```

- **Pros**: Less boilerplate, more "Go-like"
- **Cons**: Complex reflection code, harder to understand
- **Why rejected**: Added complexity doesn't aid learning

**Alternative B: Interface-Based Tools**
```go
type Tool interface {
    Name() string
    Description() string
    Schema() JSONSchema
    Execute(ctx, args) (result, error)
}
```

- **Pros**: More traditional Go interface
- **Cons**: More methods to implement, harder to compose
- **Why rejected**: Struct-based approach is simpler

**Alternative C: Function-Only Tools**
```go
type Tool struct {
    Name   string
    Schema JSONSchema
    Func   func(map[string]interface{}) (string, error)
}
```

- **Pros**: Ultra-simple
- **Cons**: No type safety, no context support
- **Why rejected**: Too primitive for real tools

## Cagent Comparison

### What Real Cagent Does

**File reference**: `/home/user/cagent/pkg/tools/tools.go:15-50`

Cagent uses a very similar structure:

```go
type Tool struct {
    Name         string
    Category     string              // Added grouping
    Description  string
    Parameters   any                 // More flexible (any JSON schema)
    OutputSchema any                 // Return type schema
    Annotations  ToolAnnotations     // UI hints
    Handler      ToolHandler
}

type ToolAnnotations struct {
    Title        string
    ReadOnlyData *ReadOnlyDataAnnotation  // For UI rendering
}
```

**Key differences**:
1. **Categories**: Groups tools (filesystem, shell, etc.)
2. **OutputSchema**: Defines expected return type
3. **Annotations**: UI/UX hints
4. **Parameters as `any`**: More flexible, less type-safe

### What We're Doing Differently

**Simplifications**:
1. **No categories**: Not needed for basic implementation
2. **No output schema**: Simpler - output is always string
3. **No annotations**: No UI yet
4. **Explicit `ToolParameters` type**: More learning-friendly

**Justification**:
- **Learning focus**: Understand core concepts first
- **Complexity reduction**: Fewer abstractions to grok
- **Future phase**: Can add categories/annotations later

**Cagent also has**:
```go
type ToolSet interface {
    Tools(ctx) ([]Tool, error)
    Instructions() string           // Additional system prompt
    Start(ctx) error                // Lifecycle management
    Stop(ctx) error
    SetElicitationHandler(...)      // MCP user input
    SetOAuthSuccessHandler(...)     // MCP OAuth
}
```

We'll add `ToolSet` in Phase 2 but skip lifecycle and MCP handlers initially.

## Trade-offs

### Benefits
✅ **Simple to understand**: Clear structure, minimal abstractions
✅ **Easy to test**: Tools are pure functions with context
✅ **Type-safe**: Go compiler catches parameter mismatches
✅ **Flexible**: Can represent any JSON Schema
✅ **Composable**: Tools can be grouped into sets
✅ **Error-friendly**: Errors flow to agent, not crash runtime

### Limitations
❌ **Manual schema creation**: No auto-generation from structs
❌ **String-based output**: Can't return structured data (yet)
❌ **No validation**: Parameters not validated against schema automatically
❌ **No versioning**: Tool schema changes break compatibility

**Mitigation**:
- **Phase 5+**: Could add reflection-based schema generation
- **Phase 6**: Structured output with JSON
- **For learning**: Manual schemas help understand JSON Schema format

## Learning Outcomes

After implementing this decision, you should understand:

1. **JSON Schema**: How to define schemas for LLM function calling
   - Type system (string, number, object, array)
   - Required vs optional parameters
   - Descriptions for LLM guidance

2. **Function Handlers**: Pattern for executable capabilities
   - Context propagation
   - Error handling in agentic systems
   - Argument parsing

3. **Tool Registration**: Dynamic capability loading
   - Map-based lookup
   - Dependency injection pattern
   - Runtime flexibility

4. **LLM Tool Calling**: How OpenAI/Anthropic function calling works
   - Tool declaration format
   - Tool call response format
   - Multi-turn conversations with tools

## References

### Cagent Source
- **File**: `/home/user/cagent/pkg/tools/tools.go`
- **Relevant types**: `Tool`, `ToolSet`, `ToolHandler`
- **Example tools**: `/home/user/cagent/pkg/tools/builtin/filesystem.go`

### External Resources
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic Tool Use](https://docs.anthropic.com/claude/docs/tool-use)
- [JSON Schema](https://json-schema.org/)
- [Go Context Package](https://pkg.go.dev/context)

### Related ADRs
- ADR-002: YAML Config Format
- ADR-006: Agentic Loop Design
- ADR-007: Tool Execution in Runtime

## Exercises

### Exercise 1: Implement a Weather Tool

**Difficulty**: ⭐⭐☆☆☆
**Time**: 30 minutes

**Task**: Create a tool that returns the weather for a given location (mock data is fine).

**Spec**:
```go
Name: "get_weather"
Description: "Get current weather for a location"
Parameters:
  - location (string, required): City name
  - units (string, optional): "celsius" or "fahrenheit"
```

**Hints**:
1. Follow the `ShellTool` example
2. Parse arguments with `json.Unmarshal`
3. Return mock data like `"Sunny, 72°F in San Francisco"`
4. Handle missing optional parameters

**Solution structure**:
```go
type WeatherTool struct{}

func (t *WeatherTool) Spec() tools.Tool {
    // TODO: Define schema
}

func (t *WeatherTool) Execute(ctx context.Context, call tools.ToolCall) (*tools.ToolResult, error) {
    // TODO: Parse args, return weather
}
```

### Exercise 2: Test Tool Error Handling

**Difficulty**: ⭐⭐⭐☆☆
**Time**: 20 minutes

**Task**: Write a test that verifies tools return errors as strings, not Go errors.

```go
func TestToolErrorHandling(t *testing.T) {
    tool := &ShellTool{}

    // Create a tool call with invalid command
    call := tools.ToolCall{
        Function: tools.FunctionCall{
            Name:      "shell",
            Arguments: `{"command": "this-command-does-not-exist"}`,
        },
    }

    // Execute tool
    result, err := tool.Execute(context.Background(), call)

    // TODO: Assert that:
    // 1. err is nil (error not propagated)
    // 2. result.Output contains "Error:"
}
```

### Exercise 3: Extend to Support File Tool

**Difficulty**: ⭐⭐⭐⭐☆
**Time**: 1 hour

**Task**: Implement a `read_file` tool with proper security checks.

**Requirements**:
1. Allow reading only from specific directories
2. Handle non-existent files gracefully
3. Support both text and binary files
4. Return helpful error messages

**Advanced**: Add support for reading line ranges (e.g., lines 10-20).

## Notes

### Future Enhancements

**Phase 5: Reflection-Based Schemas**
Could add helper to generate schemas from structs:
```go
type ReadFileArgs struct {
    Path string `json:"path" description:"File to read"`
}

schema := tools.SchemaFromStruct[ReadFileArgs]()
```

**Phase 6: Output Validation**
Could validate results against output schema:
```go
type Tool struct {
    // ...
    OutputSchema ToolParameters
}

func (r *Runtime) executeTool(call ToolCall) {
    result, err := handler(call)
    if err := validateOutput(result, tool.OutputSchema); err != nil {
        // Handle invalid output
    }
}
```

**Phase 6: Tool Versioning**
Could support multiple versions of same tool:
```go
tool := tools.Tool{
    Name:    "read_file",
    Version: "1.0.0",
    // ...
}
```

### Security Considerations

**Always validate**:
- File paths (prevent directory traversal)
- Command injection (shell metacharacters)
- Resource limits (file size, execution time)

**Example**:
```go
func (t *FilesystemTool) isAllowed(path string) bool {
    absPath, _ := filepath.Abs(path)

    for _, allowed := range t.allowedDirs {
        if strings.HasPrefix(absPath, allowed) {
            return true
        }
    }

    return false
}
```

### Common Pitfalls

**Pitfall 1**: Forgetting to set `Required` fields
```go
// Bad
Parameters: ToolParameters{
    Properties: map[string]PropertySchema{
        "path": {Type: "string"},
    },
    // Missing Required!
}

// Good
Parameters: ToolParameters{
    Properties: map[string]PropertySchema{
        "path": {Type: "string"},
    },
    Required: []string{"path"},
}
```

**Pitfall 2**: Propagating errors instead of returning them
```go
// Bad - agent never sees error
func Execute(ctx, call) (*ToolResult, error) {
    result, err := doSomething()
    if err != nil {
        return nil, err  // ❌ Error propagates up
    }
}

// Good - agent sees error and can react
func Execute(ctx, call) (*ToolResult, error) {
    result, err := doSomething()
    if err != nil {
        return &ToolResult{
            Output: fmt.Sprintf("Error: %v", err),
        }, nil  // ✅ Error becomes output
    }
}
```

**Pitfall 3**: Not handling malformed JSON arguments
```go
// Good
func Execute(ctx, call) (*ToolResult, error) {
    var args MyArgs
    if err := json.Unmarshal([]byte(call.Function.Arguments), &args); err != nil {
        return &ToolResult{
            Output: fmt.Sprintf("Invalid arguments: %v", err),
        }, nil
    }
    // ...
}
```

---

**This ADR should be implemented in Phase 2, Commit 2.1**
