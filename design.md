# Design Document

## Overview

CodeSikho implements a prediction-enforcement learning system that fundamentally changes how students learn programming by requiring active prediction of program behavior before execution. The system architecture centers around four core components: prediction capture, execution tracing, mechanical state comparison, and AI-powered verification of learner explanations.

The platform enforces a strict learning cycle: predict → execute → compare → explain → verify. This cycle ensures learners cannot passively consume content but must actively engage with code understanding at each step.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend (React + TypeScript)"
        UI[User Interface]
        PE[Prediction Editor]
        VT[Visual Tracer]
        EE[Exercise Editor]
    end
    
    subgraph "Backend (Python + FastAPI)"
        API[API Gateway]
        PS[Prediction Service]
        ES[Execution Service]
        CS[Comparison Service]
        AV[AI Verification Service]
        EM[Exercise Manager]
    end
    
    subgraph "Execution Environment"
        SE[Sandboxed Executors]
        AT[AST Tracer]
        RM[Resource Monitor]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL)]
        FS[File Storage]
        CACHE[(Redis Cache)]
    end
    
    subgraph "AI Services"
        LLM[Language Model API]
        VE[Verification Engine]
    end
    
    UI --> API
    PE --> PS
    VT --> CS
    EE --> EM
    
    PS --> DB
    ES --> SE
    CS --> CACHE
    AV --> LLM
    
    SE --> AT
    AT --> RM
    
    API --> PS
    API --> ES
    API --> CS
    API --> AV
    API --> EM
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant L as Learner
    participant UI as Frontend
    participant PS as Prediction Service
    participant ES as Execution Service
    participant CS as Comparison Service
    participant AV as AI Verifier
    
    L->>UI: Start Exercise
    UI->>PS: Request Prediction Interface
    PS->>UI: Return Prediction Form
    L->>UI: Submit Predictions
    UI->>PS: Store Predictions (Frozen)
    PS->>ES: Trigger Code Execution
    ES->>ES: Execute with Tracing
    ES->>CS: Send Execution Results
    CS->>PS: Retrieve Predictions
    CS->>CS: Compare States
    CS->>UI: Return Comparison Results
    alt Mismatches Found
        UI->>L: Show Divergences, Request Explanation
        L->>UI: Provide Explanation
        UI->>AV: Verify Explanation Quality
        AV->>UI: Return Verification Result
        alt Explanation Approved
            UI->>L: Unlock Next Content
        else Explanation Rejected
            UI->>L: Request Better Explanation
        end
    else Perfect Match
        UI->>L: Mark Complete, Unlock Next
    end
```

## Components and Interfaces

### Prediction Engine

The Prediction Engine captures and manages learner predictions before code execution.

**Core Interfaces:**
```typescript
interface PredictionCapture {
  exerciseId: string;
  predictions: {
    outputs: string[];
    variables: Record<string, any>;
    controlFlow: ExecutionPath[];
    finalState: ProgramState;
  };
  timestamp: Date;
  frozen: boolean;
}

interface PredictionService {
  capturePredictions(exerciseId: string, predictions: PredictionData): Promise<PredictionCapture>;
  freezePredictions(captureId: string): Promise<void>;
  retrievePredictions(captureId: string): Promise<PredictionCapture>;
  validatePredictionCompleteness(predictions: PredictionData): ValidationResult;
}
```

**Key Responsibilities:**
- Present appropriate prediction interfaces based on exercise type
- Validate prediction completeness before allowing execution
- Freeze predictions to prevent tampering
- Store predictions with immutable timestamps

### Execution Tracer

The Execution Tracer instruments code to capture detailed runtime behavior.

**Core Interfaces:**
```typescript
interface ExecutionTrace {
  steps: ExecutionStep[];
  finalState: ProgramState;
  outputs: string[];
  executionTime: number;
  resourceUsage: ResourceMetrics;
}

interface ExecutionStep {
  lineNumber: number;
  operation: string;
  beforeState: ProgramState;
  afterState: ProgramState;
  timestamp: number;
}

interface ExecutionService {
  executeWithTracing(code: string, language: string): Promise<ExecutionTrace>;
  instrumentCode(code: string, language: string): string;
  createSandbox(language: string): SandboxEnvironment;
}
```

**Implementation Strategy:**
- **Python**: Use `sys.settrace()` and AST manipulation for comprehensive tracing
- **JavaScript**: Leverage Babel transforms to inject tracing calls
- **Java**: Utilize bytecode instrumentation with ASM library
- **C++**: Implement GDB-based tracing with custom debugging hooks

**Tracing Granularity:**
- Variable assignments and modifications
- Function calls and returns
- Control flow decisions (if/else, loops)
- I/O operations and side effects
- Memory allocations and deallocations

### State Comparator

The State Comparator performs mechanical comparison between predictions and actual execution.

**Core Interfaces:**
```typescript
interface ComparisonResult {
  matches: boolean;
  divergences: Divergence[];
  accuracy: number;
  summary: ComparisonSummary;
}

interface Divergence {
  type: 'output' | 'variable' | 'control_flow' | 'final_state';
  location: CodeLocation;
  predicted: any;
  actual: any;
  severity: 'minor' | 'major' | 'critical';
}

interface ComparisonService {
  compareExecution(predictions: PredictionCapture, trace: ExecutionTrace): Promise<ComparisonResult>;
  identifyDivergencePoints(predictions: PredictionCapture, trace: ExecutionTrace): Divergence[];
  calculateAccuracyMetrics(result: ComparisonResult): AccuracyMetrics;
}
```

**Comparison Logic:**
- **Exact Matching**: No tolerance for output or variable value differences
- **Structural Comparison**: Deep comparison of complex data structures
- **Temporal Alignment**: Match predictions to corresponding execution steps
- **Semantic Equivalence**: Handle equivalent but differently formatted outputs

### AI Verification Engine

The AI Verification Engine evaluates learner explanations for prediction failures.

**Core Interfaces:**
```typescript
interface ExplanationVerification {
  approved: boolean;
  score: number;
  feedback: string;
  requiredImprovements: string[];
  conceptsAddressed: string[];
}

interface VerificationService {
  verifyExplanation(explanation: string, divergence: Divergence, context: ExerciseContext): Promise<ExplanationVerification>;
  generateHints(failedAttempts: ExplanationAttempt[]): Promise<string[]>;
  assessUnderstandingDepth(explanation: string): UnderstandingLevel;
}
```

**Verification Criteria:**
- **Causal Understanding**: Explanation must identify why the prediction failed
- **Technical Accuracy**: Explanation must be technically correct
- **Completeness**: Explanation must address all significant divergences
- **Depth**: Explanation must demonstrate understanding of underlying concepts

**AI Prompt Strategy:**
```
You are evaluating a programming student's explanation of why their prediction failed.

Context:
- Code: {code}
- Student predicted: {prediction}
- Actual result: {actual}
- Student explanation: {explanation}

Evaluate if the explanation demonstrates:
1. Causal understanding (why the prediction failed)
2. Technical accuracy (correct programming concepts)
3. Completeness (addresses the specific divergence)

Return: approved (boolean), score (0-100), feedback (string)
```

### Visual Execution Interface

The Visual Execution Interface provides step-by-step visualization of code execution with divergence highlighting.

**Core Components:**
- **Code Editor**: Monaco Editor with syntax highlighting and line-by-line execution indicators
- **State Visualizer**: Real-time display of variable states and memory
- **Execution Timeline**: Scrubber for stepping through execution at learner pace
- **Divergence Highlighter**: Visual markers showing prediction vs actual differences

**Visualization Techniques:**
- **Execution Pointer**: Animated indicator showing current execution line
- **Variable Watches**: Side panel showing variable values at each step
- **Call Stack Visualization**: Stack representation for function calls
- **Memory Diagrams**: Visual representation of data structures
- **Diff Highlighting**: Red/green highlighting for prediction mismatches

## Data Models

### Core Data Structures

```typescript
// Exercise Definition
interface Exercise {
  id: string;
  title: string;
  description: string;
  code: string;
  language: string;
  predictionTypes: PredictionType[];
  difficulty: number;
  concepts: string[];
  expectedBehavior: ExpectedBehavior;
}

// Learning Session
interface LearningSession {
  id: string;
  learnerId: string;
  exerciseId: string;
  predictions: PredictionCapture;
  execution: ExecutionTrace;
  comparison: ComparisonResult;
  explanations: ExplanationAttempt[];
  status: 'predicting' | 'executing' | 'explaining' | 'completed';
  startTime: Date;
  completionTime?: Date;
}

// Learner Progress
interface LearnerProgress {
  learnerId: string;
  completedExercises: string[];
  currentExercise?: string;
  blockedExercises: string[];
  accuracyStats: AccuracyStats;
  conceptMastery: Record<string, number>;
  streaks: StreakData;
}

// Prediction Data
interface PredictionData {
  outputs: OutputPrediction[];
  variables: VariablePrediction[];
  controlFlow: ControlFlowPrediction;
  finalState: StatePrediction;
}

interface OutputPrediction {
  step: number;
  expectedOutput: string;
  outputType: 'console' | 'return' | 'error';
}

interface VariablePrediction {
  variableName: string;
  step: number;
  expectedValue: any;
  expectedType: string;
}
```

### Database Schema

```sql
-- Exercises table
CREATE TABLE exercises (
    id UUID PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    code TEXT NOT NULL,
    language VARCHAR(50) NOT NULL,
    prediction_types JSONB NOT NULL,
    difficulty INTEGER NOT NULL,
    concepts TEXT[] NOT NULL,
    expected_behavior JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Learning sessions table
CREATE TABLE learning_sessions (
    id UUID PRIMARY KEY,
    learner_id UUID NOT NULL,
    exercise_id UUID REFERENCES exercises(id),
    predictions JSONB,
    execution_trace JSONB,
    comparison_result JSONB,
    explanations JSONB[],
    status VARCHAR(50) NOT NULL,
    start_time TIMESTAMP NOT NULL,
    completion_time TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Learner progress table
CREATE TABLE learner_progress (
    learner_id UUID PRIMARY KEY,
    completed_exercises UUID[],
    current_exercise UUID,
    blocked_exercises UUID[],
    accuracy_stats JSONB,
    concept_mastery JSONB,
    streaks JSONB,
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Explanation attempts table
CREATE TABLE explanation_attempts (
    id UUID PRIMARY KEY,
    session_id UUID REFERENCES learning_sessions(id),
    attempt_number INTEGER NOT NULL,
    explanation TEXT NOT NULL,
    verification_result JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Let me analyze the acceptance criteria to identify testable properties.

<function_calls>
<invoke name="prework">
<parameter name="featureName">codesikho

Based on the prework analysis, I'll now convert the testable acceptance criteria into correctness properties:

### Property 1: Prediction Interface Completeness
*For any* code exercise, the prediction interface should include all required prediction types (outputs, variable states, control flow) and prevent execution until all predictions are submitted.
**Validates: Requirements 1.1, 1.3, 1.4**

### Property 2: Prediction Immutability
*For any* submitted prediction set, the system should freeze the predictions and prevent any modifications while maintaining data integrity.
**Validates: Requirements 1.2, 1.5**

### Property 3: Comprehensive Execution Tracing
*For any* code execution, the tracer should capture all significant runtime state changes including variable assignments, function calls, control flow decisions, and output operations with sufficient detail for comparison.
**Validates: Requirements 2.1, 2.2, 2.3, 2.5**

### Property 4: Visual Execution Progression
*For any* execution trace display, the interface should show step-by-step progression with clear visual indicators and allow learner-controlled stepping with detailed state inspection.
**Validates: Requirements 2.4, 6.1, 6.5**

### Property 5: Mechanical State Comparison
*For any* completed execution with predictions, the comparator should perform exact matching comparisons for all prediction types and identify specific divergence points with precise locations.
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 6: Divergence Visualization
*For any* prediction mismatches, the visual interface should highlight divergence points with distinct markers and display predicted vs actual values side-by-side.
**Validates: Requirements 3.4, 6.2, 6.3**

### Property 7: Exercise Completion Marking
*For any* learning session where all predictions match actual execution, the system should mark the exercise as successfully completed.
**Validates: Requirements 3.5**

### Property 8: Progress Blocking Enforcement
*For any* prediction mismatches or incomplete explanations, the progress enforcer should block access to subsequent content and maintain blocks until proper resolution.
**Validates: Requirements 4.1, 4.2, 4.3**

### Property 9: Sequential Resolution Requirement
*For any* learner with multiple unresolved exercises, the system should require resolution in sequential order before unlocking new content.
**Validates: Requirements 4.5**

### Property 10: AI Verification Gating
*For any* completed understanding verification, content unlocking should only occur after AI verification confirms adequate explanation quality.
**Validates: Requirements 4.4, 5.4**

### Property 11: Explanation Quality Assessment
*For any* learner explanation submission, the AI verifier should evaluate for causal understanding rather than mere description and provide specific feedback for insufficient explanations.
**Validates: Requirements 5.1, 5.2, 5.3**

### Property 12: Progressive Hint System
*For any* multiple failed explanation attempts, the AI verifier should provide increasingly specific hints while maintaining learning rigor.
**Validates: Requirements 5.5**

### Property 13: Visual Execution Metaphors
*For any* execution flow rendering, the interface should use clear visual metaphors (highlighting, arrows, state boxes) to show program progression.
**Validates: Requirements 6.4**

### Property 14: Exercise Creation Capabilities
*For any* exercise creation session, the system should allow specification of prediction types, complexity levels, and support multiple programming languages with proper templates.
**Validates: Requirements 7.1, 7.2, 7.3**

### Property 15: Security Isolation
*For any* exercise deployment or code execution, the system should ensure proper sandboxing, security isolation, and resource constraints.
**Validates: Requirements 7.4, 8.1, 8.2, 8.3, 8.4**

### Property 16: Resource Cleanup
*For any* execution completion or timeout, the environment should clean up all resources and reset for the next execution.
**Validates: Requirements 8.5**

### Property 17: Analytics Collection and Visualization
*For any* exercise completion or progress tracking, the system should record accuracy rates, identify failure patterns, and provide visualizations with actionable insights.
**Validates: Requirements 7.5, 9.1, 9.2, 9.3, 9.4, 9.5**

### Property 18: Multi-Language Support
*For any* language selection or switching, the system should provide appropriate runtime environments, adapt interfaces to language semantics, and maintain separate progress tracking.
**Validates: Requirements 10.1, 10.2, 10.3, 10.5**

### Property 19: Cross-Language Comparison Accuracy
*For any* prediction comparisons across different programming languages, the system should account for language-specific behavior differences in state comparison.
**Validates: Requirements 10.4**

## Error Handling

### Execution Environment Errors

**Timeout Handling:**
- Execution timeouts should preserve partial traces for analysis
- Learners should receive clear feedback about infinite loops or performance issues
- Timeout thresholds should be configurable per exercise complexity

**Runtime Errors:**
- Syntax errors should be caught before execution begins
- Runtime exceptions should be captured as part of the execution trace
- Error states should be valid prediction targets for advanced exercises

**Resource Exhaustion:**
- Memory limits should trigger graceful degradation with informative messages
- CPU limits should prevent system overload while maintaining user experience
- Disk space limits should protect the host environment

### AI Verification Failures

**API Unavailability:**
- Fallback to rule-based explanation checking when AI services are unavailable
- Queue explanation requests for later processing during outages
- Provide clear status indicators for AI service health

**Verification Inconsistency:**
- Implement confidence scoring for AI verification results
- Allow manual review for borderline cases
- Track verification accuracy over time for model improvement

### Data Integrity Issues

**Prediction Corruption:**
- Implement checksums for prediction data integrity
- Provide recovery mechanisms for corrupted learning sessions
- Maintain audit logs for all prediction modifications

**Trace Corruption:**
- Validate execution traces for completeness and consistency
- Implement retry mechanisms for failed trace generation
- Provide fallback execution modes when tracing fails

## Testing Strategy

### Dual Testing Approach

CodeSikho requires both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of prediction-execution-comparison cycles
- Edge cases in code execution (empty programs, syntax errors)
- Integration points between frontend and backend services
- Error conditions and recovery mechanisms

**Property-Based Tests** focus on:
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Verification that the core learning enforcement mechanics work correctly

### Property-Based Testing Configuration

**Testing Framework:** Use Hypothesis for Python backend services and fast-check for TypeScript frontend components.

**Test Configuration:**
- Minimum 100 iterations per property test due to randomization
- Each property test must reference its design document property
- Tag format: **Feature: codesikho, Property {number}: {property_text}**

**Key Property Test Areas:**

1. **Prediction-Execution Consistency**: Generate random code samples with predictions and verify mechanical comparison accuracy
2. **Progress Enforcement**: Generate random learning sessions with mismatches and verify blocking behavior
3. **AI Verification**: Generate random explanations and verify quality assessment consistency
4. **Multi-Language Support**: Generate exercises across different languages and verify consistent behavior
5. **Security Isolation**: Generate potentially malicious code and verify sandboxing effectiveness

### Unit Testing Focus Areas

**Critical Unit Tests:**
- AST instrumentation correctness for each supported language
- Prediction interface validation logic
- State comparison algorithms for complex data structures
- AI prompt engineering and response parsing
- Database transaction integrity for learning sessions

**Integration Testing:**
- End-to-end learning session workflows
- Real-time execution tracing performance
- Frontend-backend communication protocols
- External AI service integration reliability

### Testing Data Generation

**Code Sample Generation:**
- Systematic generation of programs with known execution behaviors
- Edge cases: empty programs, infinite loops, complex data structures
- Multi-language equivalent programs for cross-language testing

**Prediction Generation:**
- Valid predictions that should match execution
- Invalid predictions that should create specific divergence patterns
- Boundary cases for prediction validation logic

**Explanation Generation:**
- High-quality explanations that demonstrate causal understanding
- Poor explanations that should be rejected by AI verification
- Edge cases for explanation parsing and evaluation