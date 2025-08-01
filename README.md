Poetry Analysis System


This project is a multi-agent system for analyzing poetry. It uses a MainAgent to classify poetry based on its content and delegate analysis to one of three sub-agents:

PoetIdentifierAgent: Identifies if the poem resembles a known poet’s style.
DramaticAgent: Detects emotional intensity, dramatic language, or psychological conflict.
NarrativeAgent: Analyzes story structure, character development, or sequence of events.

The system is built in Python, uses the Gemini API (gemini-2.0-flash) for natural language processing, and outputs results with formatted console messages.
Setup

Clone the Repository (or copy the project files to your local directory).
Install Dependencies:
Ensure Python 3.8+ is installed.
Install uv (optional, for dependency management)
Run:uv sync

(Ensure requirements.txt includes python-dotenv, rich, and any agents module dependencies.)

Configure Environment:
Create a .env file in the project root:GEMINI_API_KEY=your_api_key_here

Obtain a valid GEMINI_API_KEY from Google’s Gemini API (see <https://ai.google.dev/gemini-api>).

Verify API:
Ensure the model gemini-2.0-flash is supported by the endpoint <https://generativelanguage.googleapis.com/v1beta/openai/>.

Running the Code
Run the script:uv run  main.py

When prompted (Enter poetry text (or press Enter for default):), paste one of the test poems below or enter your own.
View the output, which includes:
Final Output: The analysis result.
Last Agent Used: The sub-agent that performed the analysis.

Test Poems
Below are 10 poems to test the system. Each includes the poem text, the expected agent, and the expected output. Copy the poem text and paste it when prompted to verify the system’s behavior.
Poem 1

Text: She sailed across the endless sea, her heart a map of scars, until the lighthouse called her home.
Expected Agent: NarrativeAgent
Expected Output:Final Output: This poem contains narrative elements:

* Story Structure: A journey begins (sailing), continues through hardship (scars), and resolves (lighthouse home).
* Character Development: The character ("She") evolves from a scarred wanderer to finding home.
* Sequence of Events: Sailing, enduring scars, reaching home, presented chronologically.
Last Agent Used: NarrativeAgent

Poem 2

Text: My soul screams in the silence, torn by shadows of regret.
Expected Agent: DramaticAgent
Expected Output:Final Output: The poetry exhibits emotional intensity and psychological conflict. "My soul screams in the silence" conveys deep anguish, while "torn by shadows of regret" suggests an internal struggle with past mistakes, amplifying the dramatic tone.
Last Agent Used: DramaticAgent

Poem 3

Text: Hope perches soft within my breast, a guest that never leaves.
Expected Agent: PoetIdentifierAgent
Expected Output:Final Output: The poetry resembles the style of Emily Dickinson. Its concise structure, use of metaphor ("Hope perches soft"), and focus on abstract emotions ("within my breast") echo Dickinson’s introspective and compact verse.
Last Agent Used: PoetIdentifierAgent

Poem 4

Text: The moon glows pale above the hill.
Expected Agent: DramaticAgent (default fallback)
Expected Output:Final Output: The poetry contains no significant emotional intensity, dramatic language, or psychological conflict. "The moon glows pale above the hill" evokes a calm, descriptive image, lacking dramatic elements.
Last Agent Used: DramaticAgent

Poem 5

Text: A knight rode forth to slay the beast, but found a friend instead.
Expected Agent: NarrativeAgent
Expected Output:Final Output: This poem contains narrative elements:

* Story Structure: A quest begins (riding to slay), shifts (meeting the beast), and resolves (friendship).
* Character Development: The knight’s intent changes from violence to camaraderie.
* Sequence of Events: Riding, confronting the beast, forming a bond, in chronological order.
Last Agent Used: NarrativeAgent

Poem 6

Text: Rage burns my veins, a fire no rain can quench.
Expected Agent: DramaticAgent
Expected Output:Final Output: The poetry exhibits strong emotional intensity. "Rage burns my veins" uses vivid imagery to convey uncontrollable anger, and "a fire no rain can quench" emphasizes its unyielding nature, creating a dramatic effect.
Last Agent Used: DramaticAgent

Poem 7

Text: Two paths diverged in autumn’s wood, I chose the one less worn.
Expected Agent: PoetIdentifierAgent
Expected Output:Final Output: The poetry resembles the style of Robert Frost. The imagery of "two paths diverged in autumn’s wood" and the theme of choice ("I chose the one less worn") reflect Frost’s use of nature as a metaphor for life decisions.
Last Agent Used: PoetIdentifierAgent

Poem 8

Text: The thief crept through the shadowed town, but dawn betrayed his flight.
Expected Agent: NarrativeAgent
Expected Output:Final Output: This poem contains narrative elements:

* Story Structure: A covert action (creeping), a setting (shadowed town), and a consequence (dawn’s betrayal).
* Character Development: The thief’s stealth is thwarted, implying a shift in fate.
* Sequence of Events: Creeping at night, caught by dawn, in chronological order.
Last Agent Used: NarrativeAgent

Poem 9

Text: My heart weeps blood beneath the stars, abandoned by the dawn.
Expected Agent: DramaticAgent
Expected Output:Final Output: The poetry exhibits emotional intensity and psychological conflict. "My heart weeps blood" conveys profound sorrow, and "abandoned by the dawn" suggests despair and isolation, creating a dramatic tone.
Last Agent Used: DramaticAgent

Poem 10

Text: Clouds drift slow across the sky.
Expected Agent: DramaticAgent (default fallback)
Expected Output:Final Output: The poetry contains no significant emotional intensity, dramatic language, or psychological conflict. "Clouds drift slow across the sky" presents a serene, neutral image, lacking dramatic elements.
Last Agent Used: DramaticAgent
"# PoetryMindAI" 
