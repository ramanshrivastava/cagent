# Mini-Cagent Project Structure Guide

This document provides the complete project structure for implementing mini-cagent as a learning project.

---

## Complete Directory Structure

```
mini-cagent/
├── README.md
├── LICENSE
├── .gitignore
├── go.mod
├── go.sum
├── Makefile
│
├── LEARNING_GUIDE.md          # Main learning guide
├── HISTORICAL_TIMELINE.md     # Timeline mapping
├── DEVELOPMENT_LOG.md         # Your personal learning notes
│
├── docs/
│   ├── README.md              # Documentation index
│   │
│   ├── adrs/                  # Architecture Decision Records
│   │   ├── 000-template.md
│   │   ├── 001-why-go.md
│   │   ├── 002-yaml-config.md
│   │   ├── 003-tool-interface.md
│   │   ├── 004-provider-abstraction.md
│   │   ├── 005-session-management.md
│   │   ├── 006-agentic-loop.md
│   │   ├── 007-tool-execution.md
│   │   ├── 008-multi-agent-delegation.md
│   │   ├── 009-streaming-architecture.md
│   │   └── 010-event-system.md
│   │
│   ├── comparisons/           # Mini vs Real cagent
│   │   ├── README.md
│   │   ├── runtime-comparison.md
│   │   ├── tool-system-comparison.md
│   │   ├── config-comparison.md
│   │   ├── provider-comparison.md
│   │   └── simplifications.md
│   │
│   ├── checkpoints/           # Learning checkpoints
│   │   ├── phase1-checkpoint.md
│   │   ├── phase2-checkpoint.md
│   │   ├── phase3-checkpoint.md
│   │   ├── phase4-checkpoint.md
│   │   └── phase5-checkpoint.md
│   │
│   ├── diagrams/              # Visual architecture
│   │   ├── architecture-overview.md
│   │   ├── agentic-loop.md
│   │   ├── multi-agent-flow.md
│   │   ├── tool-execution.md
│   │   └── streaming-events.md
│   │
│   ├── references/            # Reference materials
│   │   ├── cagent-source-map.md
│   │   ├── go-resources.md
│   │   ├── llm-resources.md
│   │   └── helpful-libraries.md
│   │
│   └── exercises/             # Hands-on exercises
│       ├── phase1-exercises.md
│       ├── phase2-exercises.md
│       ├── phase3-exercises.md
│       ├── phase4-exercises.md
│       └── phase5-exercises.md
│
├── cmd/
│   └── cagent/
│       └── main.go            # Entry point
│
├── internal/                  # Private application code
│   ├── cli/
│   │   ├── cli.go             # CLI coordinator
│   │   ├── run.go             # Run command
│   │   ├── exec.go            # Exec command
│   │   └── version.go         # Version command
│   │
│   ├── config/
│   │   ├── config.go          # Config loading
│   │   ├── types.go           # Config types
│   │   ├── validation.go      # Config validation
│   │   └── env.go             # Environment variable substitution
│   │
│   ├── agent/
│   │   ├── agent.go           # Agent abstraction
│   │   ├── team.go            # Team management
│   │   ├── options.go         # Agent options
│   │   └── prompt.go          # System prompt building
│   │
│   ├── session/
│   │   ├── session.go         # Session management
│   │   ├── message.go         # Message types
│   │   └── history.go         # History management
│   │
│   ├── runtime/
│   │   ├── runtime.go         # Core runtime
│   │   ├── event.go           # Event types (Phase 4)
│   │   ├── stream.go          # Streaming (Phase 4)
│   │   └── approval.go        # Tool approval (Phase 4)
│   │
│   ├── provider/
│   │   ├── provider.go        # Provider interface
│   │   ├── openai.go          # OpenAI implementation
│   │   ├── anthropic.go       # Anthropic implementation (Phase 5)
│   │   ├── converter.go       # Format conversions
│   │   └── pricing.go         # Token pricing (Phase 5)
│   │
│   ├── tools/
│   │   ├── tool.go            # Tool abstraction
│   │   ├── registry.go        # Tool registration
│   │   ├── schema.go          # JSON Schema helpers
│   │   │
│   │   └── builtin/           # Built-in tools
│   │       ├── shell.go
│   │       ├── filesystem.go
│   │       ├── think.go
│   │       ├── transfer.go    # Multi-agent (Phase 3)
│   │       └── memory.go      # (Optional)
│   │
│   └── teamloader/
│       ├── loader.go          # Team loading from config
│       └── builder.go         # Agent building
│
├── pkg/                       # Public API (if needed)
│   └── version/
│       └── version.go
│
├── examples/                  # Example configurations
│   ├── README.md
│   ├── basic.yaml             # Single agent
│   ├── tools-demo.yaml        # Tool usage
│   ├── multi-agent.yaml       # Multi-agent system
│   ├── python-expert.yaml     # Specialist agent
│   └── dev-team.yaml          # Full team example
│
├── tests/                     # Test files
│   ├── integration/
│   │   ├── basic_test.go
│   │   ├── tools_test.go
│   │   └── multiagent_test.go
│   │
│   └── fixtures/
│       ├── configs/
│       └── responses/
│
└── scripts/                   # Utility scripts
    ├── lint.sh
    ├── test.sh
    └── build.sh
```

---

## File Contents Templates

### Root Files

#### `README.md`
```markdown
# Mini-Cagent

A learning-focused reimplementation of the cagent multi-agent AI runtime.

## Purpose

This is a **learning project** to understand how multi-agent AI systems work by building one from scratch.

## Features

- Single and multi-agent configurations
- Tool calling (filesystem, shell, think, transfer)
- Multiple LLM providers (OpenAI, Anthropic)
- Streaming responses
- Event system
- Tool approval flow

## Getting Started

### Prerequisites
- Go 1.21+
- OpenAI API key or Anthropic API key

### Installation
```bash
git clone https://github.com/yourusername/mini-cagent
cd mini-cagent
make build
```

### Quick Start
```bash
export OPENAI_API_KEY=your_key_here
./bin/cagent run examples/basic.yaml
```

## Learning Path

1. Read [LEARNING_GUIDE.md](./LEARNING_GUIDE.md)
2. Follow [HISTORICAL_TIMELINE.md](./HISTORICAL_TIMELINE.md)
3. Complete phase-by-phase implementation
4. Review [ADRs](./docs/adrs/)
5. Complete [checkpoints](./docs/checkpoints/)

## Documentation

- [Learning Guide](./LEARNING_GUIDE.md)
- [Architecture Decisions](./docs/adrs/)
- [Comparisons with Real Cagent](./docs/comparisons/)
- [Checkpoints](./docs/checkpoints/)

## Project Status

- [x] Phase 1: Foundation
- [x] Phase 2: Tool System
- [x] Phase 3: Multi-Agent
- [x] Phase 4: Advanced Runtime
- [ ] Phase 5: Polish
- [ ] Phase 6: Extensions

## License

MIT - This is a learning project
```

#### `.gitignore`
```
# Binaries
/bin/
*.exe
*.exe~
*.dll
*.so
*.dylib

# Test binary
*.test

# Output
*.out

# Go
vendor/
go.work
go.work.sum

# IDE
.idea/
.vscode/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Logs
*.log

# Environment
.env
.env.local
```

#### `Makefile`
```makefile
.PHONY: build test lint clean install

# Build
build:
	@echo "Building mini-cagent..."
	@mkdir -p bin
	@go build -o bin/cagent cmd/cagent/main.go

# Install
install:
	@echo "Installing mini-cagent..."
	@go install cmd/cagent/main.go

# Test
test:
	@echo "Running tests..."
	@go test ./... -v

# Lint
lint:
	@echo "Linting..."
	@golangci-lint run

# Clean
clean:
	@echo "Cleaning..."
	@rm -rf bin/

# Run example
run-basic:
	@./bin/cagent run examples/basic.yaml

run-multi:
	@./bin/cagent run examples/multi-agent.yaml
```

#### `go.mod` (initial)
```go
module github.com/yourusername/mini-cagent

go 1.21

require (
    github.com/spf13/cobra v1.8.0
    gopkg.in/yaml.v3 v3.0.1
    github.com/sashabaranov/go-openai v1.17.9
)
```

---

### Documentation Files

#### `docs/README.md`
```markdown
# Mini-Cagent Documentation

## Table of Contents

### Getting Started
- [Learning Guide](../LEARNING_GUIDE.md)
- [Historical Timeline](../HISTORICAL_TIMELINE.md)

### Architecture Decisions
- [ADR Index](./adrs/README.md)

### Comparisons
- [Runtime Comparison](./comparisons/runtime-comparison.md)
- [Tool System Comparison](./comparisons/tool-system-comparison.md)

### Learning Checkpoints
- [Phase 1: Foundation](./checkpoints/phase1-checkpoint.md)
- [Phase 2: Tool System](./checkpoints/phase2-checkpoint.md)
- [Phase 3: Multi-Agent](./checkpoints/phase3-checkpoint.md)
- [Phase 4: Advanced Runtime](./checkpoints/phase4-checkpoint.md)

### Visual Diagrams
- [Architecture Overview](./diagrams/architecture-overview.md)
- [Agentic Loop](./diagrams/agentic-loop.md)
- [Multi-Agent Flow](./diagrams/multi-agent-flow.md)

### Exercises
- [Phase 1 Exercises](./exercises/phase1-exercises.md)
- [Phase 2 Exercises](./exercises/phase2-exercises.md)
```

#### `docs/adrs/000-template.md`
```markdown
# ADR-XXX: [Decision Title]

**Status**: [Proposed | Accepted | Deprecated | Superseded]
**Date**: YYYY-MM-DD
**Commit**: [hash when implemented]
**Cagent Reference**: /home/user/cagent/pkg/...
**Phase**: X.Y

## Context

What is the problem or requirement we're addressing?

What constraints exist?
- Technical constraints
- Learning constraints
- Time/complexity constraints

## Decision

What approach did we choose?

### Code Example
```go
// Illustrative implementation
type Thing struct {
    field string
}

func NewThing() *Thing {
    return &Thing{}
}
```

## Rationale

### Why This Approach?

**Reason 1**: [explanation]
- Supporting detail
- Example

**Reason 2**: [explanation]

### Alternatives Considered

**Alternative A**: [description]
- **Pros**: ...
- **Cons**: ...
- **Why rejected**: ...

**Alternative B**: [description]
- **Pros**: ...
- **Cons**: ...
- **Why rejected**: ...

## Cagent Comparison

### What Real Cagent Does

[Detailed explanation of cagent's approach]

**File reference**: `/home/user/cagent/pkg/[component]/[file].go:LineX-LineY`

**Key differences**:
- Difference 1
- Difference 2

### What We're Doing Differently

[Explanation of simplifications]

**Justification**:
- Learning focus: [aspect]
- Complexity reduction: [what we skip]
- Future phase: [what we defer]

## Trade-offs

### Benefits
✅ **Benefit 1**: [explanation]
✅ **Benefit 2**: [explanation]
✅ **Benefit 3**: [explanation]

### Limitations
❌ **Limitation 1**: [explanation]
❌ **Limitation 2**: [explanation]

**Mitigation**:
- How we address these in later phases
- Acceptable for learning purposes

## Learning Outcomes

After implementing this decision, you should understand:

1. **Concept 1**: [specific understanding]
2. **Concept 2**: [specific understanding]
3. **Concept 3**: [specific understanding]

## References

### Cagent Source
- File: `/home/user/cagent/pkg/...`
- Relevant functions/types

### External Resources
- Go documentation: [link]
- Related papers: [link]
- Blog posts: [link]

### Related ADRs
- ADR-XXX: [related decision]

## Exercises

### Exercise 1: [Name]
**Difficulty**: ⭐⭐☆☆☆
**Time**: 30 minutes

**Task**: [description]

**Hints**:
- Hint 1
- Hint 2

### Exercise 2: [Name]
**Difficulty**: ⭐⭐⭐☆☆

**Task**: [description]

## Notes

[Any additional notes, future considerations, etc.]
```

---

### Example Configurations

#### `examples/basic.yaml`
```yaml
version: "2"

agents:
  root:
    model: "gpt4"
    description: "A helpful AI assistant"
    instruction: |
      You are a helpful AI assistant.
      Be concise and accurate in your responses.
    toolsets:
      - type: think

models:
  gpt4:
    provider: "openai"
    model: "gpt-4-turbo-preview"
    temperature: 0.7
    max_tokens: 4000
```

#### `examples/tools-demo.yaml`
```yaml
version: "2"

agents:
  root:
    model: "gpt4"
    description: "Agent with tool access"
    instruction: |
      You are a helpful assistant with access to filesystem and shell tools.
      Use these tools to help users with their tasks.
    toolsets:
      - type: filesystem
      - type: shell
      - type: think
    max_iterations: 20

models:
  gpt4:
    provider: "openai"
    model: "gpt-4-turbo-preview"
    max_tokens: 4000
```

#### `examples/multi-agent.yaml`
```yaml
version: "2"

agents:
  root:
    model: "gpt4"
    description: "Main coordinator agent"
    instruction: |
      You are the main coordinator. You can delegate tasks to specialists.
      - For Python tasks, delegate to python_expert
      - For web tasks, delegate to web_specialist
    sub_agents:
      - python_expert
      - web_specialist
    toolsets:
      - type: think
    max_iterations: 20

  python_expert:
    model: "claude"
    description: "Python programming expert"
    instruction: |
      You are an expert Python programmer.
      Help with Python code, debugging, and best practices.
    toolsets:
      - type: filesystem
      - type: shell
      - type: think

  web_specialist:
    model: "gpt4"
    description: "Web scraping and HTTP specialist"
    instruction: |
      You are an expert in web scraping and HTTP requests.
      Help with web data extraction and API calls.
    toolsets:
      - type: shell
      - type: think

models:
  gpt4:
    provider: "openai"
    model: "gpt-4-turbo-preview"
    max_tokens: 4000

  claude:
    provider: "anthropic"
    model: "claude-sonnet-4-0"
    max_tokens: 8000
```

---

## Setup Instructions

### 1. Initialize Project

```bash
# Create directory
mkdir mini-cagent
cd mini-cagent

# Initialize Git
git init

# Initialize Go module
go mod init github.com/yourusername/mini-cagent

# Create directory structure
mkdir -p cmd/cagent
mkdir -p internal/{cli,config,agent,session,runtime,provider,tools/builtin,teamloader}
mkdir -p pkg/version
mkdir -p examples
mkdir -p tests/{integration,fixtures}
mkdir -p docs/{adrs,comparisons,checkpoints,diagrams,references,exercises}
mkdir -p scripts
mkdir -p bin

# Create initial files
touch README.md LICENSE .gitignore Makefile
touch LEARNING_GUIDE.md HISTORICAL_TIMELINE.md DEVELOPMENT_LOG.md
touch cmd/cagent/main.go
```

### 2. Copy Learning Materials

```bash
# Copy this guide
cp /path/to/LEARNING_GUIDE.md ./LEARNING_GUIDE.md
cp /path/to/HISTORICAL_TIMELINE.md ./HISTORICAL_TIMELINE.md
cp /path/to/PROJECT_STRUCTURE_GUIDE.md ./docs/references/
```

### 3. Create Initial Files

```bash
# Main entry point
cat > cmd/cagent/main.go << 'EOF'
package main

import (
    "fmt"
    "os"
)

func main() {
    fmt.Println("Mini-Cagent - Under Construction")
    os.Exit(0)
}
EOF

# Version
cat > pkg/version/version.go << 'EOF'
package version

const Version = "0.1.0"
EOF

# Build
go mod tidy
go build -o bin/cagent cmd/cagent/main.go

# Test
./bin/cagent
# Should print: Mini-Cagent - Under Construction
```

### 4. Set Up Development Environment

```bash
# Install dependencies
go get github.com/spf13/cobra
go get gopkg.in/yaml.v3
go get github.com/sashabaranov/go-openai

# Install development tools
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Update go.mod
go mod tidy
```

### 5. Create First Checkpoint

```bash
git add .
git commit -m "[Phase 0] Project setup - Learning environment initialized

- Created directory structure
- Added learning materials (guides, timeline, ADRs)
- Set up Go module
- Basic CLI skeleton
- Development tools configured

Learning focus: Project organization, Go project structure"
```

---

## Development Workflow

### Per-Commit Workflow

For each commit in the learning path:

1. **Read the ADR** (if exists)
   ```bash
   cat docs/adrs/00X-feature-name.md
   ```

2. **Implement the feature**
   - Write code
   - Write tests
   - Update documentation

3. **Test**
   ```bash
   make test
   make lint
   ```

4. **Create ADR** (if major decision)
   ```bash
   cp docs/adrs/000-template.md docs/adrs/00X-feature-name.md
   # Fill in the ADR
   ```

5. **Update DEVELOPMENT_LOG.md**
   ```markdown
   ## 2025-01-15 - Phase 1, Commit 1.2

   ### What I built
   - Config parsing with YAML

   ### What I learned
   - Go struct tags for YAML parsing
   - Validation patterns

   ### Challenges
   - Environment variable substitution was tricky

   ### Next steps
   - Agent abstraction
   ```

6. **Commit with descriptive message**
   ```bash
   git add .
   git commit -m "[Phase 1.2] Config parsing - YAML to structs

   Implemented config loading with:
   - YAML parsing (gopkg.in/yaml.v3)
   - Struct validation
   - Environment variable substitution

   Cagent Reference: /home/user/cagent/pkg/config/config.go
   ADR: docs/adrs/002-yaml-config.md

   Learning focus: YAML parsing, validation patterns"
   ```

### Phase Completion Workflow

At the end of each phase:

1. **Complete checkpoint**
   ```bash
   cat docs/checkpoints/phaseX-checkpoint.md
   # Answer all questions
   # Complete all exercises
   ```

2. **Write comparison document**
   ```bash
   # Compare your implementation to cagent
   # Document simplifications
   # Note learning outcomes
   ```

3. **Create phase tag**
   ```bash
   git tag -a phase1 -m "Phase 1: Foundation complete"
   ```

---

## Recommended File Creation Order

### Phase 1: Foundation

1. `cmd/cagent/main.go` - Entry point
2. `internal/cli/cli.go` - CLI structure
3. `internal/config/types.go` - Config types
4. `internal/config/config.go` - Config loading
5. `internal/agent/agent.go` - Agent abstraction
6. `internal/agent/team.go` - Team management
7. `internal/provider/provider.go` - Provider interface
8. `internal/provider/openai.go` - OpenAI implementation
9. `internal/session/message.go` - Message types
10. `internal/session/session.go` - Session management
11. `internal/runtime/runtime.go` - Basic runtime
12. `internal/teamloader/loader.go` - Team loading
13. `examples/basic.yaml` - Basic example

### Phase 2: Tools

14. `internal/tools/tool.go` - Tool abstraction
15. `internal/tools/builtin/shell.go` - Shell tool
16. `internal/tools/builtin/filesystem.go` - Filesystem tools
17. `internal/tools/builtin/think.go` - Think tool
18. Update `internal/runtime/runtime.go` - Tool execution
19. `examples/tools-demo.yaml` - Tools example

### Phase 3: Multi-Agent

20. Update `internal/agent/agent.go` - Sub-agents
21. `internal/tools/builtin/transfer.go` - Transfer tool
22. Update `internal/runtime/runtime.go` - Agent switching
23. `examples/multi-agent.yaml` - Multi-agent example

### Phase 4: Advanced

24. `internal/runtime/event.go` - Event types
25. `internal/runtime/stream.go` - Streaming
26. `internal/runtime/approval.go` - Tool approval
27. Update `internal/runtime/runtime.go` - Use events

### Phase 5: Polish

28. `internal/provider/anthropic.go` - Anthropic provider
29. `internal/provider/pricing.go` - Token pricing
30. Error handling improvements throughout

---

## Success Criteria

By the end of setup, you should have:

✅ Directory structure created
✅ Learning materials in place
✅ Go module initialized
✅ Basic CLI compiles and runs
✅ Development tools installed
✅ Git repository initialized
✅ First checkpoint complete

---

## Next Steps

1. **Read LEARNING_GUIDE.md** thoroughly
2. **Review HISTORICAL_TIMELINE.md** for context
3. **Start Phase 1, Commit 1.1** - CLI skeleton with Cobra
4. **Create ADR-001** - Why Go?
5. **Follow the phased roadmap**

---

Happy building! 🚀
