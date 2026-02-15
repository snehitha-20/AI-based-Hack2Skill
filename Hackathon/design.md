# Design Document: Smart Plant Scanner and Growth Assistant

## Overview

The Smart Plant Scanner and Growth Assistant is a multi-layered system that combines image processing, machine learning inference, and agricultural knowledge retrieval to provide comprehensive plant care guidance. The system follows a pipeline architecture where uploaded images flow through preprocessing, ML analysis, knowledge enrichment, and presentation layers.

The design emphasizes modularity, allowing ML models and data sources to be updated independently. The system prioritizes user experience by providing fast responses, clear explanations, and graceful degradation when external services are unavailable.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Interface] --> API[API Gateway]
    API --> ImageProc[Image Processing Service]
    API --> Analysis[Analysis Orchestrator]
    
    ImageProc --> Storage[Image Storage]
    
    Analysis --> MLService[ML Inference Service]
    Analysis --> KnowledgeDB[Agricultural Knowledge DB]
    Analysis --> VideoAPI[YouTube API Client]
    
    MLService --> SpeciesModel[Species Identification Model]
    MLService --> DiseaseModel[Disease Detection Model]
    MLService --> SeedModel[Seed Identification Model]
    
    KnowledgeDB --> SpeciesData[Species Information]
    KnowledgeDB --> DiseaseData[Disease & Treatment Data]
    KnowledgeDB --> ProductData[Product Recommendations]
    
    Analysis --> ResponseBuilder[Response Builder]
    ResponseBuilder --> API
```

### Component Responsibilities

1. **API Gateway**: Request routing, authentication, rate limiting
2. **Image Processing Service**: Validation, preprocessing, normalization
3. **Analysis Orchestrator**: Coordinates ML inference and knowledge retrieval
4. **ML Inference Service**: Manages model loading, inference, and confidence scoring
5. **Agricultural Knowledge DB**: Stores and retrieves plant care information
6. **YouTube API Client**: Fetches relevant video recommendations
7. **Response Builder**: Aggregates results and formats user-friendly responses

### Design Principles

- **Separation of Concerns**: Each service has a single, well-defined responsibility
- **Fail-Safe**: System continues functioning when non-critical services fail
- **Performance**: Parallel processing where possible, caching for frequent queries
- **Extensibility**: New ML models or data sources can be added without core changes

## Components and Interfaces

### 1. Image Processing Service

**Purpose**: Validate and prepare images for ML analysis

**Interface**:
```typescript
interface ImageProcessingService {
  validateImage(file: File): ValidationResult
  preprocessImage(file: File): ProcessedImage
  normalizeImage(image: ProcessedImage): NormalizedImage
}

interface ValidationResult {
  isValid: boolean
  errors: string[]
  fileSize: number
  format: string
}

interface ProcessedImage {
  data: Buffer
  width: number
  height: number
  format: string
}

interface NormalizedImage {
  data: Buffer
  width: number
  height: number
  aspectRatio: number
}
```

**Processing Pipeline**:
1. Validate file format (JPEG, PNG, HEIC, WebP)
2. Check file size (100KB - 20MB)
3. Decode image and verify integrity
4. Resize to standard dimensions (e.g., 512x512 or 1024x1024) while preserving aspect ratio
5. Normalize pixel values for ML model input
6. Return preprocessed image or error

**Error Handling**:
- Invalid format → Return error with supported formats
- File too large/small → Return error with size limits
- Corrupted image → Return error suggesting re-upload
- Processing timeout → Return error after 2 seconds

### 2. ML Inference Service

**Purpose**: Execute ML models for species identification, disease detection, and seed identification

**Interface**:
```typescript
interface MLInferenceService {
  identifySpecies(image: NormalizedImage): SpeciesResult
  detectDisease(image: NormalizedImage): DiseaseResult
  identifySeed(image: NormalizedImage): SeedResult
}

interface SpeciesResult {
  predictions: SpeciesPrediction[]
  processingTime: number
  modelVersion: string
}

interface SpeciesPrediction {
  speciesId: string
  commonName: string
  scientificName: string
  confidence: number
}

interface DiseaseResult {
  predictions: DiseasePrediction[]
  isHealthy: boolean
  processingTime: number
  modelVersion: string
}

interface DiseasePrediction {
  diseaseId: string
  diseaseName: string
  confidence: number
  severity: 'low' | 'medium' | 'high'
}

interface SeedResult {
  predictions: SeedPrediction[]
  processingTime: number
  modelVersion: string
}

interface SeedPrediction {
  seedId: string
  speciesId: string
  commonName: string
  confidence: number
}
```

**Model Management**:
- Load models on service startup
- Support multiple model versions
- Return confidence scores as percentages (0-100)
- Handle model errors gracefully with fallback responses
- Process multiple models in parallel when possible

**Confidence Interpretation**:
- High confidence: ≥ 60%
- Medium confidence: 30-59%
- Low confidence: < 30%

### 3. Agricultural Knowledge Database

**Purpose**: Store and retrieve comprehensive plant care information

**Schema**:
```typescript
interface SpeciesInfo {
  speciesId: string
  commonName: string
  scientificName: string
  family: string
  description: string
  careInstructions: CareInstructions
  growthGuide: GrowthGuide
  fertilizers: ProductRecommendation[]
}

interface CareInstructions {
  sunlight: 'full sun' | 'partial shade' | 'shade'
  wateringFrequency: string
  soilType: string[]
  temperature: TemperatureRange
  humidity: string
}

interface GrowthGuide {
  germinationTime: string
  seedDepth: string
  spacing: string
  stages: GrowthStage[]
}

interface GrowthStage {
  name: 'seedling' | 'vegetative' | 'flowering' | 'fruiting'
  duration: string
  careInstructions: string
  commonIssues: string[]
}

interface DiseaseInfo {
  diseaseId: string
  diseaseName: string
  description: string
  causes: string[]
  symptoms: string[]
  treatmentPlan: TreatmentStep[]
  prevention: string[]
  affectedSpecies: string[]
}

interface TreatmentStep {
  stepNumber: number
  action: string
  timing: string
  notes: string
}

interface ProductRecommendation {
  productType: 'fertilizer' | 'pesticide' | 'organic'
  name: string
  applicationRate: string
  timing: string
  safetyWarnings: string[]
  isOrganic: boolean
}
```

**Query Interface**:
```typescript
interface KnowledgeDatabase {
  getSpeciesInfo(speciesId: string): Promise<SpeciesInfo>
  getDiseaseInfo(diseaseId: string): Promise<DiseaseInfo>
  getTreatmentPlan(diseaseId: string): Promise<TreatmentStep[]>
  getProductRecommendations(speciesId: string, purpose: string): Promise<ProductRecommendation[]>
  searchSpecies(query: string): Promise<SpeciesInfo[]>
}
```

**Performance Requirements**:
- Query response time: < 500ms
- Support for at least 1000 plant species
- Support for at least 200 plant diseases
- Indexed by speciesId and diseaseId for fast lookups

### 4. YouTube API Client

**Purpose**: Fetch relevant educational videos for plant care and treatment

**Interface**:
```typescript
interface YouTubeAPIClient {
  searchVideos(query: string, maxResults: number): Promise<VideoRecommendation[]>
  getVideosForSpecies(speciesName: string): Promise<VideoRecommendation[]>
  getVideosForDisease(diseaseName: string): Promise<VideoRecommendation[]>
}

interface VideoRecommendation {
  videoId: string
  title: string
  channelName: string
  duration: string
  thumbnailUrl: string
  viewCount: number
  publishedDate: string
}
```

**Search Strategy**:
- For species: "{commonName} plant care guide"
- For diseases: "{diseaseName} treatment tutorial"
- Filter for videos > 2 minutes and < 30 minutes
- Prioritize videos with high view counts and recent publication dates
- Return top 3-5 most relevant videos

**Error Handling**:
- API unavailable → Return empty array, system continues
- Rate limit exceeded → Use cached results if available
- No results found → Return empty array with message

### 5. Analysis Orchestrator

**Purpose**: Coordinate the analysis pipeline and aggregate results

**Interface**:
```typescript
interface AnalysisOrchestrator {
  analyzeImage(image: NormalizedImage): Promise<AnalysisResult>
}

interface AnalysisResult {
  species: EnrichedSpeciesResult
  diseases: EnrichedDiseaseResult
  recommendations: Recommendations
  videos: VideoRecommendation[]
  processingTime: number
}

interface EnrichedSpeciesResult {
  predictions: SpeciesPrediction[]
  detailedInfo: SpeciesInfo | null
  confidence: 'high' | 'medium' | 'low'
}

interface EnrichedDiseaseResult {
  predictions: DiseasePrediction[]
  detailedInfo: DiseaseInfo[]
  treatmentPlans: TreatmentStep[][]
  isHealthy: boolean
}

interface Recommendations {
  fertilizers: ProductRecommendation[]
  pesticides: ProductRecommendation[]
  organicAlternatives: ProductRecommendation[]
  growthGuide: GrowthGuide | null
}
```

**Orchestration Flow**:
1. Receive preprocessed image
2. Execute ML models in parallel:
   - Species identification
   - Disease detection
   - Seed identification (if applicable)
3. For top species prediction:
   - Fetch species info from database
   - Fetch fertilizer recommendations
   - Fetch growth guide
   - Query YouTube API for care videos
4. For each disease prediction:
   - Fetch disease info from database
   - Fetch treatment plan
   - Fetch pesticide recommendations
   - Query YouTube API for treatment videos
5. Aggregate all results
6. Return enriched analysis result

**Parallel Processing**:
- ML models run concurrently
- Database queries batched where possible
- YouTube API calls non-blocking
- Total pipeline time target: < 10 seconds

### 6. Response Builder

**Purpose**: Format analysis results into user-friendly responses

**Interface**:
```typescript
interface ResponseBuilder {
  buildResponse(analysis: AnalysisResult): UserResponse
}

interface UserResponse {
  summary: string
  species: SpeciesSection
  health: HealthSection
  recommendations: RecommendationsSection
  growthGuide: GrowthGuideSection | null
  videos: VideoSection
  metadata: ResponseMetadata
}

interface SpeciesSection {
  identified: boolean
  topMatch: string
  confidence: string
  alternatives: string[]
  description: string
  careInstructions: string
}

interface HealthSection {
  status: 'healthy' | 'diseased' | 'uncertain'
  diseases: DiseaseDetail[]
  overallAssessment: string
}

interface DiseaseDetail {
  name: string
  confidence: string
  causes: string[]
  symptoms: string[]
  treatment: string[]
  prevention: string[]
}

interface RecommendationsSection {
  fertilizers: ProductDetail[]
  treatments: ProductDetail[]
  organicOptions: ProductDetail[]
}

interface ProductDetail {
  name: string
  type: string
  usage: string
  safetyNotes: string[]
}

interface GrowthGuideSection {
  soilType: string
  wateringSchedule: string
  sunlightNeeds: string
  germinationTime: string
  careByStage: StageDetail[]
}

interface StageDetail {
  stage: string
  duration: string
  instructions: string
}

interface VideoSection {
  careVideos: VideoRecommendation[]
  treatmentVideos: VideoRecommendation[]
}

interface ResponseMetadata {
  processingTime: number
  modelVersions: string[]
  timestamp: string
}
```

**Formatting Rules**:
- Use clear, non-technical language
- Provide explanations for technical terms
- Organize information in logical sections
- Include visual confidence indicators
- Highlight urgent actions for severe diseases
- Prioritize organic options in recommendations

## Data Models

### Core Data Types

```typescript
// Image data
type ImageFormat = 'jpeg' | 'png' | 'heic' | 'webp'
type ImageBuffer = Buffer

// Confidence levels
type ConfidenceScore = number // 0-100
type ConfidenceLevel = 'high' | 'medium' | 'low'

// Plant care
type SunlightRequirement = 'full sun' | 'partial shade' | 'shade'
type SoilType = 'sandy' | 'loamy' | 'clay' | 'peaty' | 'chalky' | 'silty'
type GrowthStageName = 'seedling' | 'vegetative' | 'flowering' | 'fruiting'

// Products
type ProductType = 'fertilizer' | 'pesticide' | 'fungicide' | 'herbicide' | 'organic'

// Disease severity
type DiseaseSeverity = 'low' | 'medium' | 'high'

// Temperature range
interface TemperatureRange {
  min: number
  max: number
  unit: 'celsius' | 'fahrenheit'
}
```

### Validation Rules

**Image Validation**:
- Supported formats: JPEG, PNG, HEIC, WebP
- File size: 100KB - 20MB
- Minimum dimensions: 224x224 pixels
- Maximum dimensions: 4096x4096 pixels

**Confidence Score Interpretation**:
- High: ≥ 60% - Display with green indicator
- Medium: 30-59% - Display with yellow indicator, suggest better image
- Low: < 30% - Display with red indicator, recommend retaking photo

**Database Constraints**:
- Species IDs: Unique, alphanumeric, max 50 characters
- Disease IDs: Unique, alphanumeric, max 50 characters
- Product names: Max 200 characters
- Treatment steps: Max 20 steps per disease
- Video recommendations: Max 5 per query

## Error Handling

### Error Categories

1. **User Input Errors**
   - Invalid image format
   - File size out of range
   - Corrupted image file
   - No plant matter detected in image

2. **Processing Errors**
   - ML model inference failure
   - Image preprocessing timeout
   - Insufficient confidence in predictions

3. **External Service Errors**
   - Database connection failure
   - YouTube API unavailable
   - API rate limit exceeded

4. **System Errors**
   - Out of memory
   - Service timeout
   - Internal server error

### Error Handling Strategies

**Graceful Degradation**:
```typescript
interface ErrorHandlingStrategy {
  // YouTube API fails → Continue without videos
  handleYouTubeFailure(): void // Return empty video array
  
  // Database query fails → Retry with exponential backoff
  handleDatabaseFailure(): Promise<void> // Retry up to 3 times
  
  // ML model fails → Return error, don't proceed
  handleMLFailure(): Error // Critical failure, inform user
  
  // Low confidence → Provide suggestions
  handleLowConfidence(): Suggestion[] // Suggest better lighting, angle
}
```

**Retry Logic**:
- Database queries: 3 retries with exponential backoff (1s, 2s, 4s)
- External APIs: 2 retries with 1s delay
- ML inference: No retries (too expensive), return error immediately

**Timeout Configuration**:
- Image preprocessing: 2 seconds
- ML inference per model: 5 seconds
- Database query: 1 second
- YouTube API: 3 seconds
- Total pipeline: 30 seconds (hard timeout)

**Error Messages**:
- User-facing: Clear, actionable, non-technical
- Logs: Detailed, with stack traces and context
- Include suggestions for resolution when possible

### Logging Strategy

```typescript
interface LogEntry {
  timestamp: string
  level: 'info' | 'warn' | 'error'
  component: string
  message: string
  context: Record<string, any>
  userId?: string
  requestId: string
}
```

**Log Levels**:
- INFO: Successful operations, performance metrics
- WARN: Degraded service, retries, low confidence
- ERROR: Failures, exceptions, timeouts

**Logged Events**:
- Image upload and validation
- ML model inference (time, confidence)
- Database queries (time, results)
- API calls (time, status)
- Errors and exceptions
- User actions and responses

## Testing Strategy

The Smart Plant Scanner requires both unit testing and property-based testing to ensure correctness across the diverse range of inputs and scenarios.

### Unit Testing Approach

Unit tests will focus on:
- **Specific examples**: Known plant images with expected species
- **Edge cases**: Empty images, corrupted files, extreme file sizes
- **Error conditions**: Invalid formats, API failures, database errors
- **Integration points**: Service communication, data transformation
- **Mock responses**: Simulated ML model outputs, database responses

### Property-Based Testing Approach

Property-based tests will verify universal properties across randomized inputs using a PBT library (e.g., fast-check for TypeScript/JavaScript, Hypothesis for Python, QuickCheck for Haskell).

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: smart-plant-scanner, Property {N}: {description}**
- Tests reference design document properties

**Test Data Generation**:
- Random image dimensions within valid ranges
- Random confidence scores (0-100)
- Random species and disease IDs
- Random file sizes and formats
- Random API response structures

### Testing Tools and Frameworks

**Recommended Stack** (language-dependent):
- **TypeScript/JavaScript**: Jest + fast-check
- **Python**: pytest + Hypothesis
- **Java**: JUnit + jqwik

### Test Coverage Goals

- Unit test coverage: > 80% of code paths
- Property test coverage: All correctness properties
- Integration test coverage: All service boundaries
- End-to-end test coverage: Critical user flows


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Image Processing Properties

**Property 1: Valid format acceptance**
*For any* file with format JPEG, PNG, HEIC, or WebP, the image validation function should accept the file format as valid.
**Validates: Requirements 1.1**

**Property 2: Invalid format rejection**
*For any* file with a format other than JPEG, PNG, HEIC, or WebP, the image validation function should reject the file with an appropriate error message.
**Validates: Requirements 1.1**

**Property 3: File size validation**
*For any* file, the validation function should accept files between 100KB and 20MB (inclusive) and reject files outside this range.
**Validates: Requirements 1.2**

**Property 4: Corrupted image error handling**
*For any* corrupted or unreadable image data, the system should return a descriptive error message rather than crashing or hanging.
**Validates: Requirements 1.4**

**Property 5: Aspect ratio preservation**
*For any* valid image, after normalization, the aspect ratio should be preserved within a tolerance of 0.01 (accounting for floating-point precision).
**Validates: Requirements 1.5**

### Species Identification Properties

**Property 6: Species identification result structure**
*For any* valid plant image, species identification should return exactly 3 predictions, each with a species ID, common name, scientific name, and confidence score between 0-100.
**Validates: Requirements 2.1, 2.2**

**Property 7: Low confidence flagging**
*For any* species identification result where all confidence scores are below 60%, the system should flag the identification as uncertain.
**Validates: Requirements 2.3**

**Property 8: Species information enrichment**
*For any* successful species identification, the top prediction should be enriched with detailed species information from the database including care instructions.
**Validates: Requirements 2.4**

### Disease Detection Properties

**Property 9: Disease detection result structure**
*For any* plant image analysis, disease detection should return a result indicating whether the plant is healthy, and if diseases are detected, each should include disease ID, name, confidence score, and severity level.
**Validates: Requirements 3.1, 3.2**

**Property 10: Disease cause information**
*For any* detected disease with confidence above 30%, the result should include probable causes retrieved from the agricultural database.
**Validates: Requirements 3.3**

**Property 11: Disease ranking by confidence**
*For any* disease detection result with multiple diseases, the diseases should be ordered by confidence score in descending order.
**Validates: Requirements 3.5**

### Treatment and Prevention Properties

**Property 12: Treatment plan structure**
*For any* detected disease, the treatment plan should contain numbered steps in sequential order (1, 2, 3, ...) with no gaps or duplicates.
**Validates: Requirements 4.1**

**Property 13: Prevention strategies inclusion**
*For any* treatment plan, prevention strategies should be included to help avoid disease recurrence.
**Validates: Requirements 4.3**

**Property 14: Treatment database sourcing**
*For any* disease with a treatment plan, the treatment information should be retrieved from the agricultural database and match the disease ID.
**Validates: Requirements 4.4**

**Property 15: Chemical safety warnings**
*For any* product recommendation of type 'pesticide' or 'fungicide' (chemical treatments), safety warnings and application instructions should be included.
**Validates: Requirements 4.5**

### Product Recommendation Properties

**Property 16: Fertilizer recommendations for species**
*For any* successful species identification, the system should provide at least one fertilizer recommendation from the database.
**Validates: Requirements 5.1**

**Property 17: Treatment product recommendations for diseases**
*For any* detected disease, the system should provide at least one pesticide or treatment product recommendation.
**Validates: Requirements 5.2**

**Property 18: Organic and chemical options**
*For any* product recommendation set, if organic alternatives exist in the database for the species or disease, both organic and chemical options should be included.
**Validates: Requirements 5.3**

**Property 19: Product application details**
*For any* product recommendation, the recommendation should include application rate and timing information.
**Validates: Requirements 5.4**

**Property 20: Organic prioritization**
*For any* product recommendation list containing both organic and chemical options, organic options should be marked as preferred or appear first in the list.
**Validates: Requirements 5.5**

### Seed Identification and Growth Guide Properties

**Property 21: Seed identification execution**
*For any* image classified as containing a seed, the system should attempt seed identification and return a result with seed predictions.
**Validates: Requirements 6.1**

**Property 22: Growth guide generation**
*For any* successful seed identification, a comprehensive growth guide should be generated and included in the response.
**Validates: Requirements 6.2**

**Property 23: Growth guide completeness**
*For any* generated growth guide, it should include all required fields: soil type requirements, watering schedule (frequency and amount), sunlight requirements, germination time range, and stage-specific care instructions for all four stages (seedling, vegetative, flowering, fruiting).
**Validates: Requirements 6.3, 6.4, 6.5, 6.6, 6.7**

### ML Model Integration Properties

**Property 24: Confidence score range**
*For any* ML model prediction (species, disease, or seed), the confidence score should be a number between 0 and 100 (inclusive).
**Validates: Requirements 7.3**

**Property 25: ML model error handling**
*For any* ML model failure or exception, the system should catch the error and return a structured error response rather than crashing.
**Validates: Requirements 7.4**

### Database Properties

**Property 26: Disease treatment completeness**
*For any* disease record in the agricultural database, a corresponding treatment protocol should exist with at least one treatment step.
**Validates: Requirements 8.3**

### Video Recommendation Properties

**Property 27: Species care video recommendations**
*For any* successful species identification, the system should attempt to fetch video recommendations for plant care (may be empty if API fails).
**Validates: Requirements 9.1**

**Property 28: Disease treatment video recommendations**
*For any* detected disease, the system should attempt to fetch video recommendations for treatment techniques (may be empty if API fails).
**Validates: Requirements 9.2**

**Property 29: Video recommendation structure**
*For any* video recommendation returned, it should include video ID, title, channel name, duration, and thumbnail URL.
**Validates: Requirements 9.3, 9.5**

**Property 30: YouTube API graceful degradation**
*For any* analysis result, if the YouTube API is unavailable or fails, the system should return the analysis with an empty video array rather than failing the entire request.
**Validates: Requirements 9.6**

### User Experience Properties

**Property 31: Confidence level indicators**
*For any* result with confidence scores, the response should include visual confidence indicators categorized as 'high' (≥60%), 'medium' (30-59%), or 'low' (<30%).
**Validates: Requirements 10.4**

### Error Handling Properties

**Property 32: No plant matter detection**
*For any* image where no recognizable plant matter is detected, the system should return an informative message indicating this and suggesting the user upload a clearer image.
**Validates: Requirements 12.1**

**Property 33: Low confidence suggestions**
*For any* ML prediction with confidence below 30%, the system should include suggestions for improving the image (better lighting, different angle, closer view).
**Validates: Requirements 12.2**

**Property 34: External API failure handling**
*For any* external API failure (YouTube, external databases), the system should continue processing with partial results and inform the user which features are unavailable.
**Validates: Requirements 12.3**

**Property 35: Database retry logic**
*For any* database query failure, the system should retry up to 3 times with exponential backoff before returning an error to the user.
**Validates: Requirements 12.4**

**Property 36: Error logging completeness**
*For any* error or exception, a log entry should be created containing timestamp, error level, component name, error message, and context information.
**Validates: Requirements 12.5**
