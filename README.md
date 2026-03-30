from flask import Flask, render_template, request
from utils.analyzer import analyze_resume

app = Flask(__name__)

@app.route('/', methods=['GET', 'POST'])
def index():
    result = None
    if request.method == 'POST':
        resume_text = request.form['resume']
        
        job_role = request.form['job_role']
        result = analyze_resume(resume_text, job_role)
    return render_template('index.html', result=result)

if __name__ == '__main__':
    app.run(debug=True)
