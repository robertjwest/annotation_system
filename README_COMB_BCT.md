# COM-B Diagnosis & BCT Selector Tool

## Overview

This web application guides users through the process of designing evidence-based behavior change interventions using the COM-B model and Behavior Change Techniques (BCTs).

## What is COM-B?

COM-B is a behavior change framework that identifies three essential conditions needed for any behavior to occur:

- **Capability**: The individual's psychological and physical capacity to engage in the activity
  - Physical Capability: Physical skills, strength, stamina
  - Psychological Capability: Knowledge, cognitive and interpersonal skills

- **Opportunity**: All factors outside the individual that make the behavior possible
  - Physical Opportunity: Time, resources, locations, cues
  - Social Opportunity: Social influences, norms, cultural factors

- **Motivation**: Brain processes that energize and direct behavior
  - Reflective Motivation: Plans, evaluations, beliefs
  - Automatic Motivation: Emotions, impulses, habits

## Features

### Step 1: Behavioral Outcome Description
- Define the target behavior you want to change
- Specify the target population
- Describe the context and current baseline behavior

### Step 2: COM-B Diagnosis
- Answer diagnostic questions across all COM-B components
- Identify barriers by marking areas where the answer is "No"
- Each question maps to specific capability, opportunity, or motivation components

### Step 3: Identified Targets
- View automatically identified COM-B barriers
- See a summary of your behavioral outcome description
- Understand which components need to be addressed

### Step 4: BCT Recommendations
- Receive tailored Behavior Change Technique recommendations
- Each BCT includes:
  - Technique name and number (from BCT Taxonomy v1)
  - Clear description of how to implement
  - Which COM-B targets it addresses

## How to Use

1. **Open the Application**
   - Simply open `comb-bct-selector.html` in any modern web browser
   - No installation or server required - runs entirely in the browser

2. **Complete Step 1: Describe Your Behavioral Outcome**
   - Fill in the target behavior (required)
   - Specify the target population (required)
   - Optionally add context and current behavior information
   - Click "Next" to proceed

3. **Complete Step 2: COM-B Diagnosis**
   - Answer all diagnostic questions
   - Select "Yes" if this is NOT a barrier
   - Select "No (Barrier)" if this IS a barrier that needs addressing
   - Select "Unsure" if you're uncertain
   - Questions are organized by:
     - Capability (5 questions)
     - Opportunity (5 questions)
     - Motivation (5 questions)
   - Click "Next" when all questions are answered

4. **Review Step 3: Identified Targets**
   - View the COM-B components identified as barriers
   - Review your behavioral outcome summary
   - Click "Next" to see BCT recommendations

5. **Explore Step 4: BCT Recommendations**
   - Review recommended Behavior Change Techniques
   - Each BCT targets at least one of your identified barriers
   - Consider combining multiple BCTs for comprehensive interventions
   - Click "Start New Diagnosis" to begin a new assessment

## Example Use Cases

### Example 1: Medication Adherence
- **Target Behavior**: Taking prescribed medication daily
- **Target Population**: Adults with hypertension
- **Likely Barriers**:
  - Capability: Forgetting to take medication
  - Opportunity: Lack of reminders/cues
- **Recommended BCTs**: Prompts/cues, Self-monitoring, Action planning

### Example 2: Physical Activity
- **Target Behavior**: 30 minutes of moderate exercise 5 days/week
- **Target Population**: Sedentary office workers
- **Likely Barriers**:
  - Motivation: Low perceived benefit
  - Opportunity: Lack of time, no social support
  - Capability: Limited exercise knowledge
- **Recommended BCTs**: Information about health consequences, Social support, Instruction on how to perform behavior, Restructuring environment

### Example 3: Dietary Change
- **Target Behavior**: Eating 5 portions of fruits/vegetables daily
- **Target Population**: University students
- **Likely Barriers**:
  - Opportunity: Limited access to fresh produce
  - Motivation: Not part of routine, preference for unhealthy foods
  - Capability: Limited cooking skills
- **Recommended BCTs**: Adding objects to environment, Prompts/cues, Behavioral practice, Graded tasks

## BCT Database

The application includes 20 commonly-used Behavior Change Techniques from the BCT Taxonomy v1 (Michie et al., 2013), including:

- Goal setting
- Problem solving
- Action planning
- Self-monitoring
- Feedback on behavior
- Social support
- Instructions and demonstrations
- Prompts and cues
- Environmental restructuring
- And more...

Each BCT is mapped to the specific COM-B components it can address.

## Technical Details

- **Technology**: Built with React 18, runs entirely in the browser
- **No Backend Required**: All logic runs client-side
- **No Data Collection**: Your responses are not stored or transmitted
- **Responsive Design**: Works on desktop, tablet, and mobile devices

## Customization

To customize the diagnostic questions or BCT database:

1. Open `comb-bct-selector.html` in a text editor
2. Find the `combQuestions` object to modify diagnostic questions
3. Find the `bctDatabase` array to add/modify BCTs
4. Ensure BCT `targets` array values match the format: `{component}_{type}`
   - Components: capability, opportunity, motivation
   - Types: physical, psychological, social, reflective, automatic

## References

- Michie, S., van Stralen, M. M., & West, R. (2011). The behaviour change wheel: A new method for characterising and designing behaviour change interventions. Implementation Science, 6(1), 42.

- Michie, S., Richardson, M., Johnston, M., et al. (2013). The behavior change technique taxonomy (v1) of 93 hierarchically clustered techniques: Building an international consensus for the reporting of behavior change interventions. Annals of Behavioral Medicine, 46(1), 81-95.

## Support

For questions or issues with this tool, please refer to the behavioral science literature on COM-B and BCT frameworks, or consult with a behavior change expert for intervention design guidance.
