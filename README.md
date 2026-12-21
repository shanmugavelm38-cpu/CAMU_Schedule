<img width="1915" height="1078" alt="image" src="https://github.com/user-attachments/assets/2dac5a42-56a6-4a69-a5a2-dbca1cc0165e" /># Ex08 CAMU Schedule using Bootstrap
## Date:20-12-2026
## reg no: 26008603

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
  <title>Class Schedule | My CAMU</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body {
      background: #f5f7fb;
    }

    .schedule-header {
      background: #183b72;
      color: #fff;
    }

    .schedule-table {
      min-width: 760px;
    }

    .schedule-table th {
      white-space: nowrap;
    }

    .class-name {
      color: #183b72;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <header class="schedule-header py-4">
    <div class="container">
      <p class="small text-uppercase fw-semibold mb-2">My CAMU</p>
      <h1 class="h2 mb-1">Class schedule</h1>
      <p class="mb-0 text-white-50">Your weekly timetable at a glance.</p>
    </div>
  </header>

  <main class="container py-4 py-md-5">
    <section class="card border-0 shadow-sm" aria-labelledby="timetable-title">
      <div class="card-body p-0">
        <div class="p-3 p-md-4 border-bottom">
          <h2 id="timetable-title" class="h5 mb-1">Weekly timetable</h2>
          <p class="text-secondary small mb-0">Sample schedule</p>
        </div>
        <div class="table-responsive">
          <table class="table table-bordered table-hover align-middle mb-0 schedule-table">
            <thead class="table-light">
              <tr>
                <th scope="col" class="ps-3">Time</th>
                <th scope="col">Monday</th>
                <th scope="col">Tuesday</th>
                <th scope="col">Wednesday</th>
                <th scope="col">Thursday</th>
                <th scope="col">Friday</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <th scope="row" class="ps-3">9:00 – 10:00</th>
                <td><span class="class-name">Mathematics</span><br><small class="text-secondary">Room 201</small></td>
                <td><span class="class-name">Physics</span><br><small class="text-secondary">Room 105</small></td>
                <td><span class="class-name">Mathematics</span><br><small class="text-secondary">Room 201</small></td>
                <td><span class="class-name">Chemistry</span><br><small class="text-secondary">Lab 2</small></td>
                <td><span class="class-name">English</span><br><small class="text-secondary">Room 110</small></td>
              </tr>
              <tr>
                <th scope="row" class="ps-3">10:15 – 11:15</th>
                <td><span class="class-name">Physics</span><br><small class="text-secondary">Room 105</small></td>
                <td><span class="class-name">Computer Science</span><br><small class="text-secondary">Lab 1</small></td>
                <td><span class="class-name">English</span><br><small class="text-secondary">Room 110</small></td>
                <td><span class="class-name">Mathematics</span><br><small class="text-secondary">Room 201</small></td>
                <td><span class="class-name">Computer Science</span><br><small class="text-secondary">Lab 1</small></td>
              </tr>
              <tr>
                <th scope="row" class="ps-3">11:30 – 12:30</th>
                <td><span class="class-name">Computer Science</span><br><small class="text-secondary">Lab 1</small></td>
                <td><span class="class-name">Chemistry</span><br><small class="text-secondary">Lab 2</small></td>
                <td><span class="class-name">Physics</span><br><small class="text-secondary">Room 105</small></td>
                <td><span class="class-name">English</span><br><small class="text-secondary">Room 110</small></td>
                <td><span class="class-name">Mathematics</span><br><small class="text-secondary">Room 201</small></td>
              </tr>
              <tr class="table-light">
                <th scope="row" class="ps-3">12:30 – 1:30</th>
                <td colspan="5" class="text-center text-secondary">Lunch break</td>
              </tr>
              <tr>
                <th scope="row" class="ps-3">1:30 – 2:30</th>
                <td><span class="class-name">Chemistry</span><br><small class="text-secondary">Lab 2</small></td>
                <td><span class="class-name">Mathematics</span><br><small class="text-secondary">Room 201</small></td>
                <td><span class="class-name">Computer Science</span><br><small class="text-secondary">Lab 1</small></td>
                <td><span class="class-name">Physics</span><br><small class="text-secondary">Room 105</small></td>
                <td><span class="class-name">Project Work</span><br><small class="text-secondary">Room 204</small></td>
              </tr>
              <tr>
                <th scope="row" class="ps-3">2:45 – 3:45</th>
                <td><span class="class-name">English</span><br><small class="text-secondary">Room 110</small></td>
                <td><span class="class-name">Project Work</span><br><small class="text-secondary">Room 204</small></td>
                <td><span class="class-name">Chemistry</span><br><small class="text-secondary">Lab 2</small></td>
                <td><span class="class-name">Computer Science</span><br><small class="text-secondary">Lab 1</small></td>
                <td><span class="class-name">Physics</span><br><small class="text-secondary">Room 105</small></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <footer class="container py-3 text-center text-secondary small">
    &copy; {% now "Y" %} My CAMU
  </footer>
</body>
</html>
```


## OUTPUT:

<img width="1915" height="1078" alt="image" src="https://github.com/user-attachments/assets/8813bfee-1a10-4a47-a6df-53ff9cefdebb" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
