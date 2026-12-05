
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Predicting Which Customers Will Leave | Licheng Qian</title>

    <style>
        :root {
            --primary: #18354a;
            --accent: #397b91;
            --background: #f4f7fa;
            --white: #ffffff;
            --text: #334155;
            --muted: #64748b;
            --border: #dce5ec;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: var(--background);
            color: var(--text);
            line-height: 1.7;
        }

        header {
            background: linear-gradient(135deg, #18354a, #28566c);
            color: white;
            padding: 65px 20px;
        }

        .hero {
            max-width: 1000px;
            margin: auto;
        }

        .back-link {
            display: inline-block;
            color: #d5e8f1;
            text-decoration: none;
            font-weight: bold;
            margin-bottom: 25px;
        }

        .back-link:hover {
            text-decoration: underline;
        }

        h1 {
            font-size: 44px;
            letter-spacing: -1px;
            margin-bottom: 10px;
        }

        main {
            max-width: 1000px;
            margin: 35px auto;
            padding: 0 20px;
        }

        section {
            background: white;
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 32px;
            margin-bottom: 25px;
            box-shadow: 0 3px 12px rgba(24,53,74,0.04);
        }

        h2 {
            color: var(--primary);
            font-size: 25px;
            margin-bottom: 22px;
            border-left: 4px solid var(--accent);
            padding-left: 13px;
        }

        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .tag {
            background: #eaf2f6;
            color: #28566c;
            border: 1px solid #d4e4ec;
            padding: 7px 15px;
            border-radius: 20px;
            font-size: 14px;
        }

        a:focus-visible {
            outline: 3px solid var(--accent);
            outline-offset: 4px;
        }

        footer {
            text-align: center;
            color: var(--muted);
            font-size: 14px;
            padding: 15px 20px 35px;
        }

        @media (max-width: 650px) {
            header {
                padding: 40px 20px;
            }

            h1 {
                font-size: 34px;
            }

            main {
                margin: 20px auto;
                padding: 0 14px;
            }

            section {
                padding: 22px;
            }

            h2 {
                font-size: 22px;
            }
        }
    </style>
</head>

<body>

    <header>
        <div class="hero">
            <a class="back-link" href="../index.html">
                &larr; Back to my portfolio
            </a>

            <h1>Predicting Which Customers Will Leave</h1>
        </div>
    </header>

    <main>

        <section>
            <h2>The Business Question</h2>
            <p>
                Which SignalBay Wireless customers are likely to cancel?
            </p>
        </section>

        <section>
            <h2>The Data</h2>
            <p>
                2,400 practice customers with their contract,
                monthly charge and support calls.
            </p>
        </section>

        <section>
            <h2>What I Did</h2>
            <p>
                I trained a decision tree in Python to sort
                customers into "stay" and "leave".
            </p>
        </section>

        <section>
            <h2>What I Found</h2>
            <p>
                Customers on month-to-month contracts who call
                support often are the most likely to leave.
            </p>
        </section>

        <section>
            <h2>Why It Matters</h2>
            <p>
                The company can call these customers first and
                fix their problems before they cancel.
            </p>
        </section>

        <section>
            <h2>Tools</h2>

            <div class="tags">
                <span class="tag">Python</span>
                <span class="tag">pandas</span>
                <span class="tag">scikit-learn</span>
            </div>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 Licheng Qian</p>
    </footer>

</body>
</html>

