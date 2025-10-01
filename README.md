# Lecture


<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8">

    <meta name="author" content="Mariusz Trzaska">
    <meta name="description" content="Lectures for Design and Analysis of Information Systems (MAS).">

    <title>Lectures for Design and Analysis of Information Systems (MAS)</title>

    <!-- Responsive hamburger menu -->
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="css/responsive-nav.css">
    <script src="scripts/responsive-nav.min.js"></script>

    <!-- table-of-content -->
    <script type="text/javascript" src="scripts/jquery-2.1.1.min.js"></script>
    <script type="text/javascript" src="scripts/table-of-content.js"></script>

    <!-- SyntaxHighlighter -->
    <script type="text/javascript" src="scripts/shCore.js"></script>
    <script type="text/javascript" src="scripts/shBrushJava.js"></script>
    <script type="text/javascript" src="scripts/shBrushCSharp.js"></script>
    <script type="text/javascript" src="scripts/shBrushPlain.js"></script>
    <link type="text/css" rel="stylesheet" href="styles/shCoreDefault.css" />
    <script type="text/javascript">
        SyntaxHighlighter.all();
    </script>

    <link type="text/css" rel="stylesheet" href="css/custom.css" />
</head>

<body>
    <div class="maincontent">

        <h1>Introduction to the Design and Analysis of Information Systems (MAS)</h1>
        <address>Author: <a href="https://www.linkedin.com/in/mariusz-trzaska-ab2a455/" rel="author">Mariusz Trzaska, Ph. D.</a></address>

        <section>
            <H2> Justification </h2>
            <p> Modern programming languages ​​are mostly based on the object paradigm. Therefore, its practical understanding is a necessary basis for working in this profession. Moreover, programmers often make systems based on analytical materials. And
                these largely use object-oriented graphical notations (such as UML). During this and the next lessons, you will deepen your theoretical bond, but first of all you will learn how to implement different concepts from object-orientness. This
                will allow you to design and implement modern business applications. </p>
        </section>

        <section>
            <h2>Introduction</h2>
            <p>
                The subject is devoted to embedding the conceptual model of the problem domain, the analysis phase effect, and the specification requirements in a specific implementation environment (both object and relational). Students will learn how to construct the
                structures necessary to embed the model, including those which do not exist in a programming language. The elements related to usability (including testing) of graphical user interfaces are also discussed. Theoretical knowledge is supported
                by the practical implementation of data structures, business logic, and simple and advanced graphical user interfaces (eg, using dedicated editors). Each student is required to carry out dynamic analysis, design and implementation work,
                based on individual user requirements. Specification requirements and static analysis should be performed while teaching the Information Systems Design (PRI) course. Similarly, students entering the MAS course
                should be able to program in some object-oriented language (Java by default).
            </p>
        </section>

        <section>
            <h2>Mini-projects</h2>
            <p>
                The aim of the mini-projects is to test the understanding of the ways of implementing individual constructs from the conceptual model (classes, associations, extent, etc.) and to cooperate with the relational model. In addition, they can be treated as
                the "foundation" of the final project (which will later be supplemented with the appropriate elements, such as the GUI). Various business constructs should be implemented occurring in the conceptual model (all technical information such
                as the number of objects in extent, setter/getter, showing objects, etc. are not relevant). It is not allowed to combine/mix examples, thus each of the constructs require a dedicated business example. The scope of assessed items is presented
                in the table below:
            </p>
            <table>
                <tr>
                    <th>
                        <p>MP1</p>
                        <p>Classes, attributes</p>
                    </th>
                    <th>
                        <p>MP2</p>
                        <p>Associations</p>
                    </th>
                    <th>
                        <p>MP3</p>
                        <p>Inheritance</p>
                    </th>
                    <th>
                        <p>MP4</p>
                        <p>Constraints</p>
                    </th>
                    <th>
                        <p>MP5</p>
                        <p>Relational model (RM)</p>
                    </th>
                </tr>
                <tr>
                    <td>
                        <ul>
                            <Li> the extent </li>
                            <li> Extent - persistency </li>
                            <li> Complex attribute </li>
                            <li> Optional attribute </li>
                            <li> Multi-valued attribute </li>
                            <li> Class attribute </li>
                            <li> Derived attribute </li>
                            <li> Class method </li>
                            <Li> Override </li>
                            <Li> Overload </li>
                        </ul>
                    </td>
                    <td>
                        <ul>
                            <li> Binary </li>
                            <li> With attribute </li>
                            <Li> Qualified </li>
                            <Li> Composition </li>
                        </ul>
                        <p>Each of the associations requires at least 1-* cardinality and automatic reverse connection.</p>
                    </td>
                    <td>
                        <ul>
                            <li>Disjoint</li>
                            <li> Abstract </li>
                            <li> Polymorphic method call </li>
                            <Li> Overlapping </li>
                            <Li> Multi inheritance </li>
                            <Li> Multi aspect</li>
                            <Li> Dynamic </li>
                        </ul>
                    </td>
                    <td>
                        <ul>
                            <Li> Attributes </li>
                            <Li> Unique </li>
                            <Li> Subset </li>
                            <Li> Ordered </li>
                            <Li> Bag </li>
                            <Li> Xor </li>
                            <li> Custom constraint </li>
                        </ul>
                    </td>
                    <td>
                        <ul>
                            <li>RM - classes</li>
                            <li>RM - association (1:* or *:* cardinalities)</li>
                            <li>RM - inheritance</li>
                        </ul>
                        <p>
                            Create a working program using the database and implementing the above structures. You can use any tools, including ORMs (such as Hibernate or Entity Framework). The archive should contain only source files (no binaries/libraries) optionally including
                            mappings (for ORMs). Do not forget about relevant examples.
                        </p>
                    </td>
                </tr>
            </table>

            <p>
                Mini-projects are a vital part of the final grade. Therefore, they should be created with a proper care. The MPx are delivered as a 7z/ZIP/RAR archive containing (a simple <b>console application</b>):
            </p>
            <ol>
                <li>source codes with comments (describing implemented constructs, API and individual implementation steps). Please follow the guidelines for your platform, eg. Java requires separate files for each public class. You do not need to include
                    binary files (libraries, images, etc);</li>
                <li><b>single class (file)</b> <i> Main.java</i> (<i>main.cs</i>, etc.) with the <code> main </code> method with commented examples showing how to use a particular construct, e.g.:
<pre class="brush: java;">
person1.setAddress(address2); // complex attribute
</pre>
                    <strong>Only</strong> commented items presented in the method will be evaluated. Projects without this class <strong> will not be evaluated</strong>;</li>
            </ol>
            <p>The archive file (<i>MPx_LastName_FirstName_Number.zip </i> where x is the mini-project number) should be placed in the appropriate EDUX folder. The deadline - see below.</p>
        </section>

        <section>
            <h2>The final project</h2>
            <p>
                The project consists of two parts: documentation and implementation. Its subject should be chosen in such a way as to be able to create an appropriate number (12 - 15) of meaningful business classes. Thus, tools, utilities, media players, etc. should
                be excluded. If in doubt, please consult the instructor.
            </p>
            <h3>Documentation</h3>
            <ol>
                <li>The documentation contains the "old" part, that is, the one that was produced on the PRI (in the form of an annex) and the "new" documentation. The "new" documentation duplicates the "old" documentation scheme, but there are some new features
                    here. Persons who do not have an "old" PRI project must develop at least: user requirements (as a "story"), use case diagram, and analytic class diagram.</li>
                <li> Use cases: The "new" use case documentation should include, in addition to the diagram duplicated from the "old" documentation, a detailed description of one non-trivial (reference to another use case) use case (according to the PRI lecture
                    material). The scenario, for this case, should be drawn up using both natural language and activity diagrams.</li>
                <li>UI design: Based on the selected, non-trivial use case, a UI design should be created (according to the guidelines given in the lecture).</li>
                <li>A dynamic analysis should be performed (i.e. use of activity, and status diagrams). Dynamic analysis usually should produce not only new methods in the class diagram, but also an explicit discussion of its effects. The "effects"
                    of dynamic analysis (perhaps not just methods, but also new attributes, new associations, etc.) should be placed in a diagram drawn from an "old" project and possibly highlighted in another color. The project must use all these types
                    of diagrams.</li>
                <li>Before the "final" class diagram, which is the basis for implementation, it is essential to include the elements specifying the design decisions made (for example, based on the relevant parts of the diagram), eg. how to implement class
                    extents, persistency.</li>
                <li>In conclusion, the "final" (implementation/project) class diagram differs from the analytical diagram provided on the PRI in the following points:
                    <ol>
                        <li>is detailed,</li>
                        <li>all constructs that do not exist in the respective programming language are replaced (according to the design decisions taken),</li>
                        <li>it is complemented by methods derived from dynamic analysis.</li>
                    </ol>
                </li>
                <li>
                    You should take care of <b>the readability of the entire documentation</b>, especially diagrams (some vector format is recommended, e. g. Enhanced Metafile). Hence, you should ensure that:
                    <ol>
                        <li>
							the UML notation is correctly applied (not “similar” graphical elements),
						</li>
						<li>
                            each of them is properly described/entitled,
                        </li>
                        <li>
                            diagrams are prepared in a suitable tool (e. g. UMLet),
                        </li>
                        <li>
                            you use fonts which are big enough (<b>A4 100% zoom view should be readable, e.g. on a printed page</b>; increase the diagram font size if required),
                        </li>
						<li>
							diagrams are not divided into parts,
						</li>
                        <li>
                            layout is clear, e.g. draw inheritance as vertical lines and associations as horizontal ones, avoid crossing lines, associations should have cardinalities and names, etc.
                        </li>
                    </ol>
                </li>
                <li>The MAS design documentation is provided as a single PDF file (name: <i>MAS_Project_LastName_FirstName_Index.PDF</i>) in the appropriate EDUX folder. The deadline - see below.</li>
                <li>Summary of the final project content (PRI + MAS):
                    <ol>
                        <li> User requirements </li>
                        <li> Use Case Diagram,</li>
                        <li> Analytical Class Diagram,</li>
                        <li> Implementation/final class diagram,</li>
                        <li> Use case scenario (as enumeration),</li>
                        <li> Activity Diagram for Use Case,</li>
                        <li> State diagram for a class,</li>
                        <li> GUI project,</li>
                        <li> Discussion of the design decisions and the effects of dynamic analysis.</li>
                    </ol>
                </li>
            </ol>

            <h3>Implementation of the final project</h3>
            <ol>
                <li>The entire structure (classes with all associations, inheritances, etc.)</li>
                <li>Methods needed to implement the selected use case (or cases)</li>
                <li>Graphical user interface elements (GUIs) that are necessary to represent a working implementation with the selected use case. Each project must have a GUI.</li>
                <li>
                    Minimum implementation of the GUI use case should involve an interaction of two classes connected with an association (required target cardinality: many), for example: We have two classes: an <i>Employee</i> and a <i>Company</i>; a
                    widget (capable of showing many items, e.g. <i>ListBox</i>) contains a list of companies, after clicking on any item should cause display another widget (capable of showing many items, e.g. <i>ListBox</i>) which contains a list of
                    its employees <strong>retrieved using a defined association</strong> (usually it means no SQL queries). GUI implementation, which only creates connections between objects and does not allow for the above interaction, is <b>not enough to pass the project</b>.
                    Similarly, solutions e.g. with a single widget, a <i>TextBox</i>, target cardinality “1” or just filtering the extent (instead of using a previously defined association) are <b>insufficient</b>.
                </li>
                <li>The implementation must contain <b>sample data</b> showing the correct operation.</li>
                <li>Pay attention to the quality and ergonomics of the GUI (eg. window scaling, color scheme, operation philosophy) - this is an important component of the final evaluation. The design and implementation of the GUI (you can use dedicated editors)
                    should be in line with the usability guidelines provided in the lecture.</li>
                <li><strong>All</strong> data (not only utilized in the UC) stored in the system, has to be persisted (eg. a file, database, dedicated library, etc.).</li>
                <li>The implementation part of the project will be individually defended during classes (see below). Source codes must be uploaded to the Gakko system according to the schedule.</li>
                <li>The implementation language can be Java, C# or C++. Other languages ​​require approval of your tutor.</li>
                <li>Each project will be <b>individually defended on the date</b> announced in the course's news (up to few days before the exam). During the process you can expect detailed questions about the implementation, eg <i>"what would happen if ..."</i>,
                    <i>"why is this done that way..."</i>, <i>"please make the following modification ..."</i>. Persons who have carried out the project themselves should not have problems answering the above questions. Lack of ability to answer the above
                    questions means <strong>no credit for the exercises</strong>.</li>
                <li>Evaluation criteria: see below.</li>
            </ol>
        </section>

        <section>
            <h2>Deadlines</h2>
            <p>Detailed information on dates is included in the course description. Post-dated work will have a reduced score (50% for mini-projects).</p>
        </section>

        <section>
            <h2>Passing the exercises</h2>
            <p>The final grade of the exercise consists of the following components: </p>
            </p>
            <ol>
                <li>
                    <p>Points for MPx (20 + 20 + 20 + 16 + 24 = 100 pts.; required minimum: 50% of the total points;)</p>
                    <p>For each of the items listed in the table for each MP, you can get the number of points calculated from the formula: (Number of points for a particular MP) / (Number of constructs), eg. MP1 for each construction can be obtained 20/10
                        = 2 points (total: 10 x 2 points = 20 points)</p>
                    <p>The number of granted points for each issue will be determined based on the correctnes, quality, completness, selected approach and readability of the code.</p>
                </li>
                <li>Evaluation of the project (it is required to get at least 50% from each part):
                    <ol>
                        <li>
                            <p>The evaluation for implementation will be issued according to the following table (prerequisite: fulfillment of the requirements in section 4.2):</p>
                            <table>
                                <thead>
                                    <tr>
                                        <th>Criterion</th>
                                        <th>Maximum points</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td>Complexity, scope and correctness of the implemented functionality</td>
                                        <td style="text-align: right;">20</td>
                                    </tr>
                                    <tr>
                                        <td>Scope and correctness of the implemented object-oriented structures</td>
                                        <td style="text-align: right;">25</td>
                                    </tr>
                                    <tr>
                                        <td>Code quality (names, comments, JavaDoc, etc.)</td>
                                        <td style="text-align: right;">5</td>
                                    </tr>
                                    <tr>
                                        <td>Elegance of the implemented solutions</td>
                                        <td style="text-align: right;">15</td>
                                    </tr>
                                    <tr>
                                        <td>Persistency</td>
                                        <td style="text-align: right;">10</td>
                                    </tr>
                                    <tr>
                                        <td>GUI implementation (including usability)</td>
                                        <td style="text-align: right;">20</td>
                                    </tr>
                                    <tr>
                                        <td>Project presentation</td>
                                        <td style="text-align: right;">5</td>
                                    </tr>
                                    <tr>
                                        <td style="text-align: right; font-weight: bold;">Total</td>
                                        <td style="text-align: right; font-weight: bold;">100</td>
                                    </tr>
                                </tbody>
                            </table>
                            <p>Based on the above scoring, an assessment is calculated: 50 pts. &rarr; 3,0; 60 pts.&rarr; 3,5; 70 pts &rarr; 4,0; 80 pts &rarr; 4,5; 90 pts &rarr; 5,0.</p>
                        </li>
                        <li>
                            <p>The assessment for the documentation will be issued in accordance with the following table (prerequisite: meeting the requirements from 4.1):</p>
                            <table>
                                <thead>
                                    <tr>
                                        <th>Criterion</th>
                                        <th>Maximum points</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td>Scope of the business field</td>
                                        <td style="text-align: right;">10</td>
                                    </tr>
                                    <tr>
                                        <td>Documentation of the use case (scenario and diagrams)</td>
                                        <td style="text-align: right;">10</td>
                                    </tr>
                                    <tr>
                                        <td>Correctness and completness of the design class diagram</td>
                                        <td style="text-align: right;">35</td>
                                    </tr>
                                    <!-- <tr>
                                        <td>Correctness and completness of the interaction diagram</td>
                                        <td style="text-align: right;">10</td>
                                    </tr> -->
                                    <tr>
                                        <td>Correctness and completness of the activity diagram</td>
                                        <td style="text-align: right;">10</td>
                                    </tr>
                                    <tr>
                                        <td>Correctness and completness of the state diagram</td>
                                        <td style="text-align: right;">10</td>
                                    </tr>
                                    <tr>
                                        <td>Design of the GUI</td>
                                        <td style="text-align: right;">10</td>
                                    </tr>
                                    <tr>
                                        <td>Discussion of the design decisions</td>
                                        <td style="text-align: right;">10</td>
                                    </tr>
                                    <tr>
                                        <td>Readability and organization of the document</td>
                                        <td style="text-align: right;">5</td>
                                    </tr>
                                    <tr>
                                        <td style="text-align: right; font-weight: bold;">Total</td>
                                        <td style="text-align: right; font-weight: bold;">100</td>
                                    </tr>
                                </tbody>
                            </table>
                            <p>Based on the above scoring, an assessment is calculated: 50 pts. &rarr; 3,0; 60 pts.&rarr; 3,5; 70 pts &rarr; 4,0; 80 pts &rarr; 4,5; 90 pts &rarr; 5,0.</p>
                        </li>
                    </ol>
                </li>
            </ol>
            <p>You must receive a positive grade from each part. Therefore, people who, for example, pass mini-projects and do not complete the final project will not pass the classes.</p>
            <p>In addition, you can earn 5% of the total points for solving each of the tasks given in the lectures. These bonus points are added to the total number of points only if you have at least 50% points.</p>
        </section>

		<section>
			<h2>Plagiarism</h2>
			<p>All submitted source codes (mini-projects, final project) will undergo <strong>anti-plagiarism procedure</strong>. If borrowings from other programs are detected:</p>
			<ol>
				<li>all programs where common code was detected <strong>receive 0 points</strong>;</li>
				<li><strong>it is not possible to send a corrected version of such a program</strong>, which may lead to <strong>failing the exercises</strong> without a chance to correct them in the current semester;</li>
				<li>no determination will be made to investigate who copied the source codes from whom.</li>
			</ol>
		</section>

        <section>
            <h2>The final exam</h2>
            <p>The MAS exam consists of two parts (the sum of points counts):</p>
            <ol>
                <li>Test. You should rate each question (Y/N). The correct answer is +2 point, wrong -2 point, no answer 0 point;</li>
                <li>Assigment. Describe and briefly discuss how to implement selected constructs in the given class diagram.</li>
            </ol>
            <p>There are no exam exemptions.</p>
            <p>Sample MAS exam: <a href="http://www.mtrzaska.com/mas-exam">http://www.mtrzaska.com/mas-exam</a>.</p>
        </section>

        <section>
            <h2>Complementary materials</h2>
            <ol>
                <li><a href="http://www.mtrzaska.com/mas-en">Electronic version of lectures for full-time studies</a>
                </li>
                <li>
                    <div>
                        Sample programming tasks
                    </div>
                    <div>
                        <a href="http://www.mtrzaska.com/plik/mas-en/mas-programming-tasks">These sample programming tasks</a> are only intended to guide programming material (learned during previous courses) and their solutions will not be assessed as
                        part of the subject MAS (Modeling and Analysis of Information Systems). Students entering the MAS course should be able to solve the vast majority of the tasks.
                    </div>
                </li>
                <li>Free on-line books:
                    <ul>
                        <li>Bruce Eckel - Thinking in Java: <a href="http://www.mindview.net/Books/TIJ/">http://www.mindview.net/Books/TIJ/</a>
                        </li>
                        <li>Allen B. Downey - How to Think Like a Computer Scientist: Java Version: <a href="http://www.greenteapress.com/thinkapjava/">http://www.greenteapress.com/thinkapjava/</a>
                        </li>
                        <li>Robert Sedgewick and Kevin Wayne - Introduction to Programming in Java: An Interdisciplinary Approach: <a href="http://introcs.cs.princeton.edu/home/">http://introcs.cs.princeton.edu/home/</a>
                        </li>
                    </ul>
                </li>
                <li>All books related to conceptual modeling (based on UML) - the corresponding list can be found in the description of the PRI</li>
                <li>Programming books (e.g. for Java or C#).</li>
            </ol>
        </section>

        <section>
            <h2>Implementation tools</h2>
            <p>
                Due to the fact that there is quite a large choice of technology for project implementation, there is no mandatory tool list. However, below is a list of tools that may be useful:
            </p>
            <ul>
                <li>CASE tools (diagram editors):
                    <ul>
                        <li>UMLet (<i>open-source</i>, multi-platform): <a href="https://www.umlet.com/">https://www.umlet.com//</a>,</li>
                        <li>Modelio (<i>open-source</i>, multi-platform): <a href="https://www.modelio.org/">https://www.modelio.org/</a>
                        </li>
                        <li>Visual Paradigm Community Edition: <a href="http://www.visualparadigm.com">http://www.visualparadigm.com</a>
                        </li>
                        <li>ArgoUML: <a href="http://argouml.tigris.org/">http://argouml.tigris.org/</a>
                        </li>
                        <li>MagicDraw Community Edition: <a href="http://www.magicdraw.com">http://www.magicdraw.com</a>
                        </li>
                        <li>StarUML: <a href="http://staruml.sourceforge.net/en/">http://staruml.sourceforge.net/en/</a>
                        </li>
                        <li>NetBeans for Java: <a href="http://www.netbeans.org/">http://www.netbeans.org/</a> (allows, among others things, creating UML diagrams and generating source code)</li>
                        <li>MS Visio (available under ELMS for PJATK students)</li>
                        <li>Extensive list of tools: <a href="http://en.wikipedia.org/wiki/List_of_UML_tools">http://en.wikipedia.org/wiki/List_of_UML_tools</a>
                        </li>
                    </ul>
                </li>
                <li>IDE
                    <ul>
                        <li>Eclipse for Java: <a href="http://www.eclipse.org/">http://www.eclipse.org/</a>
                        </li>
                        <li>NetBeans for Java: <a href="http://www.netbeans.org/">http://www.netbeans.org/</a>
                        </li>
                        <li>IntelliJ IDEA Community Edition: <a href="http://www.jetbrains.com/idea/">http://www.jetbrains.com/idea/</a>
                        </li>
                        <li>MS Visual Studio</li>
                    </ul>
                </li>
                <li>GUI editors
                    <ul>
                        <li>included in NetBeans;</li>
                        <li>for Eclipse: Jigloo SWT/Swing GUI Builder (http://www.cloudgarden.com/jigloo/);</li>
                        <li>for Eclipse: WindowBuilder Pro (<a href="http://code.google.com/intl/pl/webtoolkit/tools/wbpro">http://code.google.com/intl/pl/webtoolkit/tools/wbpro</a>);</li>
                        <li>included in MS Visual Studio.</li>
                    </ul>
                </li>
            </ul>
        </section>

        <div class="uwaga">
            <p>Most of the theoretical concepts discussed on the MAS have been introduced and thoroughly discussed on the PRI. On MAS we are concerned with their practical use (implementation). Consequently, people who have difficulty understanding them
                should start by remembering the PRI material.</p>
            <p>
                The same applies to Java programming.
            </p>
        </div>

        <img width="75%" src="images/kursy-dofinansowanie.png" alt="Dofinansowanie stworzenia kursów" />

    </div>

    <script type="text/javascript">
        createTableOfContent();
        var nav = responsiveNav(".nav-collapse");
    </script>

</body>

</html>
