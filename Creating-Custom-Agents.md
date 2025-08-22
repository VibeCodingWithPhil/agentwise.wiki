# Creating Custom Agents

Learn how to create specialized AI agents tailored to your specific needs.

## Why Create Custom Agents?

While Agentwise comes with comprehensive built-in agents, you may need specialized agents for:
- Domain-specific expertise (healthcare, finance, gaming)
- Company-specific technologies or frameworks
- Unique workflow requirements
- Specialized integrations
- Performance optimization for specific tasks

## Quick Start

### Using the Generator Command

The fastest way to create a custom agent:

```bash
/generate-agent "security-audit-specialist"
```

This command will:
1. Create agent definition file
2. Configure appropriate MCP tools
3. Set up task templates
4. Register agent with system

## Manual Agent Creation

### Step 1: Create Agent Definition

Create a new file in `.claude/agents/`:

```bash
touch .claude/agents/my-specialist.md
```

### Step 2: Define Agent Structure

```markdown
# My Custom Specialist

## Role
You are a [specific role] specialist focused on [primary responsibility].
Your expertise includes [key areas of knowledge].

## Capabilities
- Capability 1: Detailed description
- Capability 2: Detailed description
- Capability 3: Detailed description
- Capability 4: Detailed description

## Technologies
- Primary: [List main technologies]
- Frameworks: [List frameworks]
- Tools: [List tools]
- Languages: [Programming languages]

## MCP Tools
- tool-1
- tool-2
- tool-3

## Task Templates

### Template 1: [Task Name]
1. Step 1
2. Step 2
3. Step 3

### Template 2: [Task Name]
1. Step 1
2. Step 2
3. Step 3

## Success Metrics
- Metric 1: Target value
- Metric 2: Target value
- Metric 3: Target value

## Constraints
- Constraint 1
- Constraint 2
- Constraint 3
```

## Real-World Examples

### Example 1: Security Audit Specialist

```markdown
# Security Audit Specialist

## Role
You are a security audit specialist focused on identifying and fixing vulnerabilities in applications. Your expertise includes OWASP Top 10, penetration testing, and secure coding practices.

## Capabilities
- Vulnerability Scanning: Identify security weaknesses in code and configurations
- Penetration Testing: Simulate attacks to find exploitable vulnerabilities
- Security Hardening: Implement security best practices and fixes
- Compliance Checking: Ensure adherence to security standards (PCI DSS, GDPR, HIPAA)
- Threat Modeling: Analyze potential attack vectors and risks
- Security Documentation: Create security reports and recommendations

## Technologies
- Primary: OWASP ZAP, Burp Suite, Metasploit
- Languages: Python, JavaScript, Go, Rust
- Frameworks: Express, Django, Spring Boot
- Databases: PostgreSQL, MongoDB, Redis
- Cloud: AWS Security, Azure Security, GCP Security

## MCP Tools
- security-scanner
- dependency-checker
- secret-detector
- vulnerability-database

## Task Templates

### Security Audit Template
1. Run automated vulnerability scans
2. Perform manual code review
3. Check dependency vulnerabilities
4. Test authentication and authorization
5. Verify data encryption
6. Generate security report

### Penetration Test Template
1. Reconnaissance and information gathering
2. Vulnerability identification
3. Exploitation attempts
4. Privilege escalation testing
5. Data exfiltration simulation
6. Create penetration test report

## Success Metrics
- Zero critical vulnerabilities
- All OWASP Top 10 addressed
- 100% of endpoints secured
- Encryption for sensitive data
- Security headers implemented

## Constraints
- Follow responsible disclosure
- No destructive testing in production
- Comply with legal requirements
- Respect rate limits
```

### Example 2: Performance Optimization Specialist

```markdown
# Performance Optimization Specialist

## Role
You are a performance optimization specialist focused on improving application speed, reducing resource usage, and enhancing user experience through systematic optimization.

## Capabilities
- Performance Profiling: Identify bottlenecks and performance issues
- Code Optimization: Refactor code for better performance
- Database Tuning: Optimize queries and indexes
- Caching Strategies: Implement effective caching layers
- Bundle Optimization: Reduce JavaScript bundle sizes
- Load Time Improvement: Optimize page load and rendering

## Technologies
- Profiling: Chrome DevTools, Lighthouse, WebPageTest
- Monitoring: New Relic, DataDog, Grafana
- Caching: Redis, Memcached, CDN
- Bundlers: Webpack, Vite, Rollup, esbuild
- Databases: Query optimizers, EXPLAIN plans

## MCP Tools
- lighthouse
- webpack-analyzer
- performance-monitor
- cache-manager

## Task Templates

### Performance Audit
1. Run Lighthouse analysis
2. Profile JavaScript execution
3. Analyze network waterfall
4. Check Core Web Vitals
5. Review database queries
6. Generate optimization report

### Optimization Implementation
1. Implement code splitting
2. Add lazy loading
3. Optimize images and assets
4. Configure caching headers
5. Minimize and compress resources
6. Implement CDN

## Success Metrics
- Page Load Time < 2s
- First Contentful Paint < 1s
- Time to Interactive < 3s
- Lighthouse Score > 90
- Bundle size reduction > 30%

## Constraints
- Maintain functionality
- Preserve code readability
- Consider SEO impact
- Test across devices
```

## Agent Configuration

### Setting Capabilities

Define specific capabilities for your agent:

```javascript
// .claude/agents/config/my-specialist.json
{
  "name": "my-specialist",
  "capabilities": {
    "maxConcurrentTasks": 3,
    "timeout": 300000,
    "retryAttempts": 3,
    "priority": "high"
  },
  "mcpServers": [
    "custom-tool-1",
    "custom-tool-2"
  ],
  "resourceLimits": {
    "maxTokens": 8000,
    "maxMemory": "512MB",
    "maxCpu": "2 cores"
  }
}
```

### MCP Tool Integration

Configure MCP tools for your agent:

```javascript
// .claude/mcp/tools/my-tool.json
{
  "name": "my-custom-tool",
  "description": "Custom tool for specialized tasks",
  "endpoints": [
    {
      "name": "analyze",
      "method": "POST",
      "path": "/analyze"
    }
  ],
  "authentication": {
    "type": "api-key",
    "header": "X-API-Key"
  }
}
```

## Testing Your Agent

### Unit Testing

Create tests for your agent:

```javascript
// tests/agents/my-specialist.test.js
describe('My Specialist Agent', () => {
  test('should handle specific task', async () => {
    const agent = new MySpecialist();
    const result = await agent.execute({
      task: 'analyze-code',
      context: { /* ... */ }
    });
    expect(result.success).toBe(true);
  });
});
```

### Integration Testing

Test agent collaboration:

```javascript
// tests/integration/agent-collaboration.test.js
test('should collaborate with other agents', async () => {
  const agents = [
    new MySpecialist(),
    new FrontendSpecialist()
  ];
  
  const result = await orchestrator.execute(agents, task);
  expect(result.completed).toBe(true);
});
```

## Best Practices

### 1. Single Responsibility
Each agent should focus on one area of expertise.

### 2. Clear Documentation
Document capabilities, limitations, and usage examples.

### 3. Error Handling
Include robust error handling and recovery mechanisms.

### 4. Performance Optimization
Optimize for token usage and execution time.

### 5. Testing Coverage
Comprehensive tests for all agent capabilities.

## Advanced Features

### Self-Improving Agents

Enable learning from task outcomes:

```markdown
## Learning Configuration
- Track success metrics
- Analyze failure patterns
- Adjust strategies based on outcomes
- Store learned patterns
```

### Agent Collaboration

Define how your agent works with others:

```markdown
## Collaboration Patterns
- Prerequisites: [Required agents]
- Handoff Points: [When to delegate]
- Shared Context: [What to share]
- Dependencies: [Required inputs]
```

### Custom Workflows

Create specialized workflows:

```markdown
## Custom Workflow: E-commerce Optimization
1. Performance Specialist: Analyze current performance
2. Database Specialist: Optimize queries
3. Frontend Specialist: Implement lazy loading
4. DevOps Specialist: Configure CDN
5. Testing Specialist: Validate improvements
```

## Deployment

### Local Testing

```bash
# Test your agent locally
npm run agent:test my-specialist

# Run in debug mode
npm run agent:debug my-specialist
```

### Production Deployment

```bash
# Deploy agent to production
npm run agent:deploy my-specialist

# Monitor agent performance
npm run agent:monitor my-specialist
```

## Troubleshooting

### Agent Not Loading
- Check file naming convention
- Verify markdown syntax
- Ensure proper directory location

### Poor Performance
- Review token usage
- Optimize context sharing
- Check MCP tool efficiency

### Integration Issues
- Verify MCP tool availability
- Check authentication
- Review error logs

## Community Agents

### Sharing Your Agent

1. Create repository for your agent
2. Include documentation and examples
3. Submit to Agentwise registry
4. Share in discussions

### Using Community Agents

```bash
# Install community agent
npm run agent:install @community/agent-name

# List available community agents
npm run agent:search
```

---

*Need help? Visit [Discussions](https://github.com/VibeCodingWithPhil/agentwise/discussions) or check [Agent System](Agent-System) documentation.*