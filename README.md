

<body>



<h1>Categorization of Employee Comments</h1>



<p>This script is designed to process and analyze employee comment data from Excel files.<br>

It focuses on <strong>data cleaning, keyword-based thematic categorization, and summarization</strong>, providing insights into patterns of feedback, reasons for departures, or employee concerns.</p>



<p>The approach is <strong>rule-based</strong>, using predefined keyword lists for each theme. This allows a quick, interpretable classification without relying on complex machine learning models.</p>



<hr>



<h2>Table of Contents</h2>

<ul>

<li><a href="#installation">Installation</a></li>

<li><a href="#usage">Usage</a></li>

<li><a href="#script-overview--rationale">Script Overview \& Rationale</a></li>

<li><a href="#step-by-step-breakdown">Step-by-Step Breakdown</a></li>

<li><a href="#keywords--thematic-categorization">Keywords \& Thematic Categorization</a></li>

<li><a href="#output">Output</a></li>

<li><a href="#notes">Notes</a></li>

</ul>



<hr>



<h2 id="installation">Installation</h2>

<p>Ensure you have <strong>Python 3.8+</strong> installed. Then install the required libraries:</p>

<pre><code>pip install pandas openpyxl

\# pandas: used for loading, manipulating, and saving Excel data efficiently.

\# openpyxl: enables reading and writing .xlsx files via pandas.

</code></pre>



<h2 id="usage">Usage</h2>

<p>Set the path to your Excel file:</p>

<pre><code>df = pd.read\_excel('C:\\\\Users\\\\YourUsername\\\\Downloads\\\\download.xlsx')</code></pre>



<p>Run the script:</p>

<pre><code>python categorize\_comments.py</code></pre>



<p>After execution, the script will generate a new Excel file:</p>

<ul>

<li><strong>Planilha com Temas.xlsx</strong> containing the original comments and a new column indicating the theme of each comment.</li>

</ul>



<h2 id="script-overview--rationale">Script Overview \& Rationale</h2>

<p>This script follows a <strong>cleaning → transformation → categorization → summarization</strong> workflow:</p>

<ul>

<li><strong>Data Loading:</strong> Using <code>pandas.read\_excel()</code> to read structured Excel data.</li>

<li><strong>Data Inspection:</strong> Displaying the first rows (<code>df.head()</code>) and dataset info (<code>df.info()</code>) to validate columns, data types, and completeness.</li>

<li><strong>Data Cleaning:</strong>

<ul>

<li>Fill missing values in the comments column with an empty string (<code>fillna('')</code>), ensuring no errors in string operations.</li>

<li>Convert all comments to lowercase for consistent keyword matching (<code>str.lower()</code>).</li>

</ul>

</li>

<li><strong>Keyword-Based Thematic Categorization:</strong>

<ul>

<li>Define themes and associated keywords.</li>

<li>Count occurrences of keywords to summarize the dataset.</li>

<li>Categorize each comment according to which theme’s keywords appear.</li>

</ul>

</li>

<li><strong>Output:</strong> Save the categorized DataFrame to Excel, ready for reporting or further analysis.</li>

</ul>



<h3>Rationale for this approach:</h3>

<ul>

<li><strong>Interpretability:</strong> Each theme is explicitly defined, making it easy to understand why a comment was categorized in a certain way.</li>

<li><strong>Simplicity:</strong> Keyword matching avoids the need for training a machine learning model, which is faster and sufficient for structured HR comments.</li>

<li><strong>Flexibility:</strong> Themes and keywords can be updated based on new insights or feedback categories.</li>

</ul>



<h2 id="step-by-step-breakdown">Step-by-Step Breakdown</h2>



<h3>1. Set Pandas Display Options</h3>

<pre><code>pd.set\_option('display.max\_rows', None)

pd.set\_option('display.max\_columns', None)</code></pre>

<ul>

<li>Ensures all rows and columns are visible during inspection.</li>

<li>Useful for debugging large datasets.</li>

</ul>



<h3>2. Load Excel Data</h3>

<pre><code>df = pd.read\_excel('C:\\\\Users\\\\FabianaKuhlmann\\\\Downloads\\\\download.xlsx')</code></pre>

<p>Reads data into a pandas DataFrame for structured processing.</p>



<h3>3. Inspect Data</h3>

<pre><code>print(df.head().to\_markdown(index=False))

print(df.info())</code></pre>

<ul>

<li>Provides a quick overview of data content, column names, types, and non-null counts.</li>

<li>Markdown output makes it readable in logs or notebooks.</li>

</ul>



<h3>4. Handle Missing Values</h3>

<pre><code>df\['Motivo detalhado (observações)'] = df\['Motivo detalhado (observações)'].fillna('')</code></pre>

<p>Replaces missing comment entries with empty strings to prevent errors in string operations.</p>



<h3>5. Normalize Text</h3>

<pre><code>df\['Motivo detalhado (observações)'] = df\['Motivo detalhado (observações)'].str.lower()</code></pre>

<p>Converts all text to lowercase to ensure case-insensitive keyword matching.</p>



<h2 id="keywords--thematic-categorization">Keywords \& Thematic Categorization</h2>

<p>The script defines 9 main themes, each with a set of related keywords:</p>

<table>

<tr><th>Theme</th><th>Keywords / Example Words</th></tr>

<tr><td>Performance</td><td>performance, resultado, atingir, desempenho, entregue, metas</td></tr>

<tr><td>Behavioral</td><td>comportamental, comportamento, atitude, postura, conduta, faltas, atestados</td></tr>

<tr><td>Personal</td><td>pessoal, familiar, saúde, psicológico</td></tr>

<tr><td>Opportunity</td><td>oportunidade, crescimento, desenvolvimento, carreira, evolução</td></tr>

<tr><td>Compensation</td><td>remuneração, salário, benefícios, bônus, incentivo</td></tr>

<tr><td>Management</td><td>gestão, liderança, gerência, supervisor, coordenador, feedback</td></tr>

<tr><td>Culture</td><td>cultura, clima, ambiente, equipe, conflito, time</td></tr>

<tr><td>Communication</td><td>comunicação, alinhamento, clareza, informação</td></tr>

<tr><td>Processes</td><td>processo, procedimento, sistema, ferramenta, burocracia</td></tr>

</table>



<h3>How categorization works:</h3>

<ul>

<li>The function <code>categorize\_comment()</code> iterates through each theme’s keywords.</li>

<li>If any keyword is found in the comment, the corresponding theme is assigned.</li>

<li>Comments without matches are categorized as "Others".</li>

<li>This approach allows a transparent, rule-based classification of free-text comments.</li>

</ul>



<h2 id="output">Output</h2>

<ul>

<li>A new column <strong>Tema</strong> is added to the DataFrame, indicating the category of each comment.</li>

<li>Excel output: <strong>Planilha com Temas.xlsx</strong></li>

<li>Example output structure:</li>

</ul>

<table>

<tr><th>Motivo detalhado (observações)</th><th>Tema</th></tr>

<tr><td>Lack of alignment with the team</td><td>Communication</td></tr>

<tr><td>Did not meet quarterly targets</td><td>Performance</td></tr>

<tr><td>Family issues affecting daily routine</td><td>Personal</td></tr>

<tr><td>...</td><td>...</td></tr>

</table>

<p>Keyword counts are also printed to summarize the prevalence of each theme in the dataset.</p>



<h2 id="notes">Notes</h2>

<ul>

<li>This is a <strong>keyword-based, deterministic approach</strong>; accuracy depends on the comprehensiveness of the keyword dictionary.</li>

<li>Ideal for structured HR comments where common themes are repeated across records.</li>

<li>Keywords can be expanded or adjusted to reflect organizational terminology.</li>

<li>For larger datasets or multi-language analysis, consider using NLP techniques like TF-IDF or transformer-based models for automated theme extraction.</li>

</ul>



</body>

</html>



