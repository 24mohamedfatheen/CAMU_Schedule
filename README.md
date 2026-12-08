# Ex08 CAMU Schedule using Bootstrap
## Date:8/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU Schedule</title>
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
      rel="stylesheet"
      integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH"
      crossorigin="anonymous">
  </head>
  <body class="bg-light">
    <nav class="navbar navbar-dark bg-primary">
      <div class="container">
        <a class="navbar-brand fw-semibold" href="#">CAMU Schedule</a>
        <span class="navbar-text text-white">Weekly timetable</span>
      </div>
    </nav>

    <main class="container py-4 py-md-5">
      <div class="row justify-content-center">
        <div class="col-12 col-xl-10">
          <header class="mb-4">
            <p class="text-primary fw-semibold text-uppercase mb-2">Class planner</p>
            <h1 class="h2 mb-2">Class Timetable</h1>
            <p class="text-secondary mb-0">Your weekly schedule at a glance.</p>
          </header>

          <div class="table-responsive rounded shadow-sm">
            <table class="table table-bordered table-striped table-hover align-middle text-center mb-0">
              <caption class="caption-top bg-white px-3 py-2 text-secondary">
                Sample weekly class schedule
              </caption>
              <thead class="table-primary">
                <tr>
                  <th scope="col">Time</th>
                  <th scope="col">Monday</th>
                  <th scope="col">Tuesday</th>
                  <th scope="col">Wednesday</th>
                  <th scope="col">Thursday</th>
                  <th scope="col">Friday</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <th scope="row">9:00 – 10:00</th>
                  <td>Mathematics</td>
                  <td>Programming</td>
                  <td>Mathematics</td>
                  <td>Database Systems</td>
                  <td>Programming</td>
                </tr>
                <tr>
                  <th scope="row">10:00 – 11:00</th>
                  <td>Web Technology</td>
                  <td>Mathematics</td>
                  <td>Programming</td>
                  <td>Web Technology</td>
                  <td>Database Systems</td>
                </tr>
                <tr class="table-light">
                  <th scope="row">11:00 – 11:15</th>
                  <td colspan="5" class="fw-semibold text-secondary">Short Break</td>
                </tr>
                <tr>
                  <th scope="row">11:15 – 12:15</th>
                  <td>Database Systems</td>
                  <td>Web Technology</td>
                  <td>Computer Networks</td>
                  <td>Mathematics</td>
                  <td>Computer Networks</td>
                </tr>
                <tr>
                  <th scope="row">12:15 – 1:15</th>
                  <td>Computer Networks</td>
                  <td>Database Systems</td>
                  <td>Web Technology</td>
                  <td>Programming</td>
                  <td>Web Technology</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </main>

    <footer class="border-top bg-white py-3">
      <div class="container text-center text-secondary">
        <small>Created by Mohamed Fatheen</small>
      </div>
    </footer>
  </body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
