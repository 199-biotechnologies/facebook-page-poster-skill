# Facebook Page Photo Poster

Post photos to a Facebook Page with AI-generated Gen Z-style captions.

## Arguments
- `$ARGUMENTS` - Facebook Page name/URL to post to (required when running)

## Prerequisites
- Playwright browser automation available
- Anthropic API key configured
- Facebook logged in via browser session
- Photos in ~/Pictures/ folder (DSC*.jpg or DSC*.JPG)

## Workflow

### Step 1: Load Configuration
Read the audience guidelines from your configured `facebook-audience.md` file to understand:
- Target audience demographics
- Caption tone and style guidelines
- Emoji usage rules
- What to avoid

### Step 2: Find Available Photos
Search for photos matching pattern `DSC*.jpg` or `DSC*.JPG` in `~/Pictures/` and subdirectories.

List all found photos and let the user select which folder/photos to use, OR use all photos from a specified subfolder.

### Step 3: Generate Posting Schedule
Create a schedule from morning (8 AM) to evening (8 PM) with:
- Random intervals between 50-70 minutes
- Track which photos have been posted (create/update a log file)
- Skip photos already posted today

### Step 4: For Each Scheduled Post

#### 4a. Analyze the Image
Use Claude's vision capability to analyze the photo and understand:
- What's in the image (people, setting, activity)
- The mood/vibe
- Key elements to highlight

#### 4b. Generate Caption
Based on the image analysis and audience guidelines, generate a Gen Z-appropriate caption with:
- Hook or question opening
- 3-6 relevant emojis
- Under 150 words
- 3-5 hashtags
- Engagement prompt or thought-provoking ending

#### 4c. Post to Facebook Page
Using Playwright browser automation:
1. Navigate to the specified Facebook Page
2. Click "Create post" or photo upload button
3. Upload the image file
4. Add the generated caption
5. Click Post/Publish
6. Log the successful post with timestamp

### Step 5: Scheduling Options

**Option A: Immediate Sequential Posting (with delays)**
Post photos one after another with random 50-70 minute delays between each.

**Option B: Generate Schedule File**
Create a schedule file with exact times and let user manually trigger or set up cron.

**Option C: Background Process**
Run as background task that wakes up at scheduled times to post.

## Execution Commands

When invoked, ask the user:
1. Which photo folder to use (show available subfolders)
2. How many photos to post today
3. Start time for first post
4. Which scheduling option (A, B, or C)
5. Confirm the Facebook Page name/URL

## Safety Checks
- Preview each caption before posting (optional)
- Confirm Facebook login status before starting
- Check for rate limiting
- Log all actions for audit trail

## Example Usage
```
/facebook-post "Your Page Name"
```

Then follow prompts to select photos and schedule.
