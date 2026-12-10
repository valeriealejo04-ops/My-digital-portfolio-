
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Digital Academic Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f6fb;
            color: #333;
            line-height: 1.6;
        }

        header {
            background: #263c70;
            color: white;
            padding: 25px 10%;
            text-align: center;
        }

        header h1 {
            font-size: 30px;
        }

        header p {
            margin-top: 5px;
        }

        nav {
            background: #17294f;
            padding: 15px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 10;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 12px;
            font-size: 14px;
            font-weight: bold;
        }

        nav a:hover {
            color: #a9c8ff;
        }

        .hero {
            background: linear-gradient(135deg, #263c70, #668bd0);
            color: white;
            text-align: center;
            padding: 85px 20px;
        }

        .hero h2 {
            font-size: 38px;
            margin-bottom: 10px;
        }

        .hero p {
            font-size: 17px;
        }

        .btn {
            display: inline-block;
            margin-top: 20px;
            padding: 12px 25px;
            background: white;
            color: #263c70;
            text-decoration: none;
            border-radius: 25px;
            font-weight: bold;
        }

        section {
            padding: 55px 10%;
            scroll-margin-top: 65px;
        }

        section h2 {
            color: #263c70;
            text-align: center;
            margin-bottom: 25px;
            font-size: 28px;
        }

        .card {
            background: white;
            padding: 25px;
            margin-bottom: 20px;
            border-radius: 12px;
            box-shadow: 0 3px 12px rgba(0,0,0,0.08);
        }

        .card h3 {
            color: #344f89;
            margin-bottom: 10px;
        }

        .skills {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
        }

        .skill {
            background: #e1eaff;
            color: #263c70;
            padding: 20px;
            text-align: center;
            border-radius: 10px;
            font-weight: bold;
        }

        .project {
            border-left: 5px solid #668bd0;
        }

        .project a {
            color: #263c70;
            font-weight: bold;
        }

        footer {
            background: #17294f;
            color: white;
            text-align: center;
            padding: 20px;
        }

        @media (max-width: 600px) {
            header h1 {
                font-size: 23px;
            }

            nav a {
                display: inline-block;
                margin: 5px;
                font-size: 12px;
            }

            .hero h2 {
                font-size: 28px;
            }

            section {
                padding: 40px 6%;
            }
        }
    </style>
</head>

<body>

    <!-- HEADER -->
    <header>
        <h1>My Digital Academic Portfolio</h1>
        <p>ISC101 - Introduction to Computing</p>
    </header>

    <!-- NAVIGATION -->
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About Me</a>
        <a href="#accomplishments">Accomplishments</a>
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
        <a href="#reflection">Reflection</a>
    </nav>

    <!-- HOME -->
    <div class="hero" id="home">
        <h2>Welcome to My Portfolio!</h2>
        <p>Hello! Welcome to my digital academic portfolio.</p>
        <p>This website showcases my learning experiences,
           activities, projects, and skills in computing.</p>
        <a href="#about" class="btn">Explore My Portfolio</a>
    </div>

    <!-- ABOUT ME -->
    <section id="about">
        <h2>About Me</h2>

        <div class="card">
            <h3>Personal Introduction</h3>
            <p>
                Hello! My name is <b>[Your Name]</b>.
                I am a first-year college student at
                the State University of Northern Negros.
                I am currently taking the
                <b>[Your Course]</b> program.
            </p>
            <br>
            <p>
                I am a student who wants to learn more
                about technology and computers. I enjoy
                discovering new things and improving
                my knowledge and skills.
            </p>
            <br>
            <p>
                My goal is to become more confident in
                using computers and applying what I learn
                to my future career.
            </p>
        </div>
    </section>

    <!-- ACADEMIC ACCOMPLISHMENTS -->
    <section id="accomplishments">
        <h2>Academic Accomplishments</h2>

        <div class="card">
            <h3>Introduction to HTML</h3>
            <p>
                Learned the basic structure of an HTML
                document and how to create web pages
                using different HTML elements.
            </p>
        </div>

        <div class="card">
            <h3>CSS Styling</h3>
            <p>
                Practiced using CSS to add colors,
                backgrounds, spacing, fonts, and layouts
                to make web pages more attractive.
            </p>
        </div>

        <div class="card">
            <h3>PHP Loops and Arrays</h3>
            <p>
                Practiced using for loops, while loops,
                foreach loops, and arrays to solve
                programming exercises.
            </p>
        </div>

        <div class="card">
            <h3>PHP Functions and Methods</h3>
            <p>
                Learned how to create functions,
                use parameters, return values, and
                understand basic PHP classes and methods.
            </p>
        </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects">
        <h2>My Projects</h2>

        <div class="card project">
            <h3>Project 1: PHP Loops and Arrays</h3>
            <p>
                This activity helped me understand how
                loops and arrays work in PHP. I practiced
                creating multiplication tables,
                countdowns, and working with array data.
            </p>
            <p><b>Subject:</b> Introduction to Computing</p>
        </div>

        <div class="card project">
            <h3>Project 2: PHP Functions and Methods</h3>
            <p>
                In this activity, I practiced creating
                PHP functions and using parameters,
                return statements, and simple classes.
            </p>
            <p><b>Subject:</b> Introduction to Computing</p>
        </div>

        <div class="card project">
            <h3>Project 3: Digital Academic Portfolio</h3>
            <p>
                This website is my digital portfolio.
                It presents my academic activities,
                projects, computing skills, and
                learning experiences.
            </p>
            <p><b>Subject:</b> ISC101</p>
        </div>

        <p>
            <i>Note: Add screenshots of your actual
            activities and projects here.</i>
        </p>
    </section>

    <!-- SKILLS -->
    <section id="skills">
        <h2>My Skills</h2>

        <div class="skills">
            <div class="skill">HTML Basics</div>
            <div class="skill">CSS Styling</div>
            <div class="skill">PHP Basics</div>
            <div class="skill">Problem Solving</div>
            <div class="skill">Basic Coding</div>
            <div class="skill">Creativity</div>
            <div class="skill">Computer Literacy</div>
            <div class="skill">Time Management</div>
        </div>
    </section>

    <!-- REFLECTION -->
    <section id="reflection">
        <h2>My Reflection</h2>

        <div class="card">
            <h3>My Learning Experience</h3>
            <p>
                Throughout this course, I learned many
                things about computers and programming.
                I discovered how HTML and CSS are used
                to create websites and how PHP is used
                to perform different programming tasks.
            </p>
            <br>
            <p>
                At first, I experienced difficulties
                understanding some codes and fixing
                errors. However, through practice and
                patience, I slowly improved my skills
                and understanding.
            </p>
            <br>
            <p>
                This course taught me that learning
                computer programming requires effort,
                patience, and continuous practice.
                I am proud of what I have learned,
                and I want to continue improving
                my knowledge and skills.
            </p>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <p>My Digital Academic Portfolio</p>
        <p>ISC101 - Introduction to Computing</p>
        <p>© 2026 | Created by [Your Name]</p>
    </footer>

</body>
</html>
