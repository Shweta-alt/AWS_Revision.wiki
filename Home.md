<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AWS IAM Guide</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 900px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        h1, h2 {
            text-align: center;
            color: #333;
        }
        .section {
            margin-bottom: 20px;
            padding: 10px;
            background: #f9f9f9;
            border-radius: 5px;
        }
        .code {
            background: black;
            color: #00ff00;
            padding: 10px;
            border-radius: 5px;
            overflow-x: auto;
        }
        .accordion {
            background-color: #eee;
            cursor: pointer;
            padding: 10px;
            width: 100%;
            border: none;
            text-align: left;
            outline: none;
            font-size: 18px;
            transition: 0.3s;
        }
        .active, .accordion:hover {
            background-color: #ccc;
        }
        .panel {
            padding: 0 10px;
            display: none;
            background-color: white;
            overflow: hidden;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 AWS IAM Guide</h1>
        <p>Learn AWS IAM concepts in an interactive and engaging way.</p>
        
        <button class="accordion">🔑 Introduction to AWS IAM</button>
        <div class="panel">
            <p>AWS IAM (Identity and Access Management) is a security service that helps you manage access to AWS resources.</p>
        </div>
        
        <button class="accordion">🛡️ Authentication vs Authorization</button>
        <div class="panel">
            <p><strong>Authentication</strong>: Verifies the identity of a user.</p>
            <p><strong>Authorization</strong>: Determines what a user can do.</p>
        </div>
        
        <button class="accordion">🛠️ IAM Policy Example</button>
        <div class="panel">
            <pre class="code">
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-secure-bucket"
    }
  ]
}
            </pre>
        </div>
    </div>
    
    <script>
        var acc = document.getElementsByClassName("accordion");
        for (var i = 0; i < acc.length; i++) {
            acc[i].addEventListener("click", function() {
                this.classList.toggle("active");
                var panel = this.nextElementSibling;
                if (panel.style.display === "block") {
                    panel.style.display = "none";
                } else {
                    panel.style.display = "block";
                }
            });
        }
    </script>
</body>
</html>
