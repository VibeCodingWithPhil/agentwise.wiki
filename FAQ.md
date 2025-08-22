# FAQ

Frequently asked questions about Agentwise multi-agent orchestration.

## General Questions

### What is Agentwise?

**Q**: What exactly is Agentwise and how does it work?

**A**: Agentwise is a multi-agent orchestration system that extends Claude Code's capabilities by enabling parallel execution of specialized AI agents. It dramatically reduces development time from hours to minutes while maintaining exceptional code quality. The system coordinates 8+ specialized agents (frontend, backend, database, testing, etc.) working together on software projects, achieving 30-40% token reduction and 5-10x faster development compared to traditional methods.

### How is Agentwise different from regular AI coding assistants?

**Q**: What makes Agentwise unique compared to other AI development tools?

**A**: Key differentiators include:
- **Multi-agent architecture**: Multiple specialized agents work in parallel
- **61+ MCP integrations**: Extensive tool ecosystem
- **Token optimization**: 30-40% cost reduction through intelligent optimization
- **Local-first architecture**: Privacy and security focused
- **Complete project generation**: Full applications in minutes, not hours
- **Context sharing**: Agents share knowledge to avoid redundant work

## Getting Started

### System Requirements

**Q**: What are the minimum system requirements for Agentwise?

**A**: 
- **Node.js**: 18.0.0 or higher
- **Memory**: 4GB RAM minimum, 8GB recommended
- **Storage**: 2GB available disk space
- **Operating System**: macOS 10.15+, Ubuntu 18.04+, Windows 10+
- **Claude Code CLI**: Latest version installed

### Installation Issues

**Q**: I'm getting installation errors. How do I fix them?

**A**: Common solutions:
1. **Update Node.js**: Ensure you're running Node.js 18+
2. **Clear npm cache**: `npm cache clean --force`
3. **Use correct permissions**: Avoid using `sudo` with npm
4. **Check network connectivity**: Ensure you can access npm registry
5. **Install dependencies**: `npm install -g @modelcontextprotocol/server-*`

**Q**: How do I verify my installation is working?

**A**:
```bash
agentwise --version
agentwise system:health
agentwise mcp:test-all
```

## Usage and Features

### Project Creation

**Q**: What types of projects can Agentwise create?

**A**: Agentwise supports various project types:
- **Web Applications**: React, Vue, Angular with Node.js/Python backends
- **Mobile Apps**: React Native, Flutter applications
- **API Services**: REST, GraphQL APIs with databases
- **Desktop Applications**: Electron, Tauri applications
- **Microservices**: Distributed service architectures
- **Static Sites**: JAMstack, documentation sites

**Q**: How long does it take to generate a complete project?

**A**: Typical generation times:
- **Simple project**: 2-5 minutes
- **Medium complexity**: 5-15 minutes
- **Complex enterprise app**: 15-30 minutes
- **Microservices architecture**: 20-45 minutes

### Agent Capabilities

**Q**: Can I create custom agents for specific domains?

**A**: Yes! Agentwise supports custom agent creation:
1. Create agent definition in `.claude/agents/`
2. Define capabilities and tools
3. System auto-discovers and registers the agent
4. Use in project workflows

Example:
```javascript
// .claude/agents/mobile-specialist.json
{
  "name": "mobile-specialist",
  "capabilities": ["react-native", "flutter", "ios", "android"],
  "tools": ["react-native-cli", "flutter", "xcode"],
  "priority": "medium"
}
```

**Q**: Which agents are included by default?

**A**: Built-in specialized agents:
- **Frontend Specialist**: React, Vue, Angular, UI/UX
- **Backend Specialist**: Node.js, Python, Go, APIs
- **Database Specialist**: PostgreSQL, MongoDB, schema design
- **DevOps Specialist**: Docker, Kubernetes, CI/CD
- **Testing Specialist**: Jest, Cypress, Playwright
- **Designer Specialist**: UI/UX, design systems
- **Research Agent**: Requirements analysis, best practices

## Performance and Optimization

### Token Usage

**Q**: How does Agentwise achieve 30-40% token reduction?

**A**: Through multiple optimization techniques:
- **Context compression**: Smart compression without quality loss
- **Template reuse**: Reusable patterns for common code structures
- **Context sharing**: Agents share information to avoid redundancy
- **Incremental processing**: Break large tasks into smaller chunks
- **Caching**: Cache frequently used components and patterns

**Q**: Can I control my token budget?

**A**: Yes, comprehensive budget management:
```json
{
  "tokens": {
    "budget": 100000,
    "optimization": "adaptive",
    "alerts": {
      "warning": 0.8,
      "critical": 0.95
    }
  }
}
```

### Performance Optimization

**Q**: My projects are generating slowly. How can I improve performance?

**A**: Performance optimization strategies:
1. **Increase agent concurrency**: Allow more agents to work in parallel
2. **Enable aggressive optimization**: Use maximum token compression
3. **Use templates**: Enable template reuse for common patterns
4. **Check system resources**: Ensure adequate RAM and CPU
5. **Optimize network**: Use fast internet connection for API calls

```bash
# Quick performance boost
npm run performance:optimize
```

## Technical Questions

### MCP Integration

**Q**: What are MCP servers and why are they important?

**A**: MCP (Model Context Protocol) servers provide specialized tools and capabilities to agents:
- **File System**: Read/write project files
- **GitHub**: Repository operations, CI/CD
- **Databases**: Query execution, schema management
- **Cloud Services**: AWS, GCP, Azure integrations
- **Development Tools**: Docker, Kubernetes, Terraform

**Q**: How do I add new MCP servers?

**A**:
```bash
# Install MCP server
npm install -g @modelcontextprotocol/server-example

# Configure in .claude/claude_desktop_config.json
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-example"]
    }
  }
}
```

### Configuration

**Q**: Where are configuration files stored?

**A**: Configuration locations:
- **Project config**: `.claude/config.json`
- **MCP servers**: `.claude/claude_desktop_config.json`
- **Agent definitions**: `.claude/agents/`
- **Templates**: `.claude/templates/`
- **Global config**: `~/.claude/global_config.json`

**Q**: How do I backup my configuration?

**A**:
```bash
# Backup all configuration
npm run config:backup

# Restore configuration
npm run config:restore backup-file.tar.gz
```

## Troubleshooting

### Common Errors

**Q**: I'm getting "Agent not responding" errors. How do I fix this?

**A**: Solutions:
1. **Check agent status**: `npm run agents:status`
2. **Restart agent**: `npm run agent:restart <agent-name>`
3. **Increase timeout**: Update timeout in configuration
4. **Check resources**: Ensure adequate system resources
5. **Review logs**: `npm run agents:logs <agent-name>`

**Q**: My MCP servers aren't working. What should I check?

**A**: MCP troubleshooting:
1. **Verify installation**: Check if MCP server is installed
2. **Test connectivity**: `npm run mcp:test <server-name>`
3. **Check configuration**: Validate server configuration
4. **Review permissions**: Ensure proper file/API permissions
5. **Check logs**: `npm run mcp:logs <server-name>`

### Quality Issues

**Q**: The generated code has bugs or quality issues. How can I improve this?

**A**: Quality improvement strategies:
1. **Use production profile**: `agentwise create --quality production`
2. **Enable validation**: Turn on linting and formatting
3. **Provide detailed requirements**: More specific input = better output
4. **Review and iterate**: Use feedback to improve results
5. **Custom templates**: Create templates for your standards

## Pricing and Licensing

### Cost Structure

**Q**: How much does it cost to use Agentwise?

**A**: Agentwise pricing is based on token usage:
- **Token costs**: Pay for Claude API tokens used
- **Optimization savings**: 30-40% reduction in token usage
- **Efficiency gains**: 5-10x faster development reduces overall costs
- **No additional licensing**: Agentwise itself is proprietary software

**Q**: How can I estimate costs for my project?

**A**: Cost estimation factors:
- **Project complexity**: More complex = more tokens
- **Optimization level**: Higher optimization = lower costs
- **Agent efficiency**: Specialized agents use tokens more efficiently
- **Template reuse**: More reuse = lower costs

Use the cost calculator: `npm run cost:estimate`

### Licensing

**Q**: What is Agentwise's license model?

**A**: Agentwise is proprietary software with the following terms:
- **Commercial use**: Permitted under license
- **Distribution**: Contact for enterprise licensing
- **Modifications**: Limited to configuration and custom agents
- **Support**: Included with license

See [License](License) for full terms.

## Security and Privacy

### Data Handling

**Q**: How does Agentwise handle my code and data?

**A**: Security and privacy measures:
- **Local-first architecture**: Processing happens locally when possible
- **No code storage**: Generated code stays on your machine
- **Encrypted transmission**: API calls use TLS encryption
- **Minimal data sharing**: Only necessary context sent to APIs
- **User control**: You control what data is shared

**Q**: Is it safe to use Agentwise for proprietary projects?

**A**: Yes, with proper configuration:
- **Configure file access restrictions**
- **Use local MCP servers when possible**
- **Review and sanitize prompts**
- **Enable audit logging**
- **Follow security best practices**

See [Security](Security) for detailed guidelines.

## Advanced Usage

### Enterprise Deployment

**Q**: Can Agentwise be deployed in enterprise environments?

**A**: Yes, enterprise features include:
- **Team collaboration**: Shared configurations and templates
- **Access controls**: Role-based permissions
- **Audit logging**: Comprehensive activity logs
- **Integration**: SSO, LDAP, enterprise tools
- **Scaling**: Multi-node deployments
- **Support**: Enterprise support packages available

**Q**: How do I scale Agentwise for multiple developers?

**A**: Scaling strategies:
1. **Shared configuration**: Central config management
2. **Template library**: Shared project templates
3. **Agent pools**: Distributed agent execution
4. **Load balancing**: Distribute workload across instances
5. **Monitoring**: Centralized monitoring and alerting

### Custom Development

**Q**: Can I extend Agentwise with custom functionality?

**A**: Extension options:
- **Custom agents**: Create domain-specific agents
- **MCP servers**: Build custom tool integrations
- **Templates**: Create project templates
- **Plugins**: API-based extensions
- **Workflows**: Custom orchestration patterns

**Q**: Is there an API for integrating Agentwise with other tools?

**A**: Yes, comprehensive APIs available:
- **REST API**: Full system control
- **WebSocket API**: Real-time updates
- **CLI API**: Command-line integration
- **SDK**: JavaScript/Python SDKs
- **Webhooks**: Event-driven integrations

See [API Reference](API-Reference) for details.

## Support and Community

### Getting Help

**Q**: Where can I get help if I'm stuck?

**A**: Support channels:
- **Documentation**: Comprehensive Wiki and guides
- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: Community Q&A
- **Discord**: Real-time chat support (@vibecodingwithphil)
- **Email**: Direct support for enterprise users

**Q**: How do I report bugs or request features?

**A**: Bug reporting process:
1. **Check existing issues**: Search GitHub issues
2. **Gather information**: System details, logs, reproduction steps
3. **Create detailed issue**: Use issue templates
4. **Provide examples**: Include minimal reproduction case
5. **Follow up**: Respond to questions and feedback

**Q**: Can I contribute to Agentwise development?

**A**: Yes! Contribution opportunities:
- **Bug fixes**: Submit pull requests
- **Feature development**: Propose and implement features
- **Documentation**: Improve guides and examples
- **Agent development**: Create new specialized agents
- **Testing**: Help with testing and quality assurance

See [Contributing](Contributing) for guidelines.

### Learning Resources

**Q**: Are there tutorials or examples to learn from?

**A**: Learning resources:
- **Quick Start Guide**: Step-by-step introduction
- **Video Tutorials**: Visual learning content
- **Case Studies**: Real-world implementation examples
- **Example Projects**: Sample applications and templates
- **Best Practices**: Optimization and usage guidelines

**Q**: Is there a community of Agentwise users?

**A**: Active community channels:
- **GitHub Discussions**: Technical discussions and ideas
- **Discord Server**: Real-time community chat
- **Twitter/X**: Updates and community highlights (@VibeCodingWithPhil)
- **LinkedIn**: Professional network and case studies

---

*Still have questions? Check our [Documentation](Home), join our [Discord](https://discord.gg/agentwise), or [open an issue](https://github.com/VibeCodingWithPhil/agentwise/issues) on GitHub.*