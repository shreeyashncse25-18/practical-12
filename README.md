<html>
<head>
    <title>Practical 12 - Bootstrap | CS25044</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container-fluid">
    <a class="navbar-brand" href="#home">My Website | CS25044</a>
    <button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#menu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="menu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link active" href="#home">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
        <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
      </ul>
    </div>
  </div>
</nav>

<div id="carouselExample" class="carousel slide" data-bs-ride="carousel">
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="https://images.unsplash.com/photo-1555215695-3004980ad54e?w=1200&h=400&fit=crop" class="d-block w-100">
    </div>
    <div class="carousel-item">
      <img src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?w=1200&h=400&fit=crop" class="d-block w-100">
    </div>
    <div class="carousel-item">
      <img src="https://images.unsplash.com/photo-1580273916550-e323be2ae537?w=1200&h=400&fit=crop" class="d-block w-100">
    </div>
  </div>
  <button class="carousel-control-prev" data-bs-target="#carouselExample" data-bs-slide="prev">
    <span class="carousel-control-prev-icon"></span>
  </button>
  <button class="carousel-control-next" data-bs-target="#carouselExample" data-bs-slide="next">
    <span class="carousel-control-next-icon"></span>
  </button>
</div>

<div id="home" class="container mt-5">
  <div class="row">
    <div class="col-md-4">
      <div class="card shadow">
        <img src="https://images.unsplash.com/photo-1555215695-3004980ad54e?w=300&h=200&fit=crop" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Card 1</h5>
          <p class="card-text">This is a sample card using Bootstrap.</p>
          <a href="#about" class="btn btn-primary">Read More</a>
        </div>
      </div>
    </div>
    <div class="col-md-4">
      <div class="card shadow">
        <img src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?w=300&h=200&fit=crop" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Card 2</h5>
          <p class="card-text">Bootstrap makes designing easy.</p>
          <button class="btn btn-success" onclick="alert('Bootstrap provides ready-made components like Navbar, Cards, and Carousel for fast responsive design.')">Click Me</button>
        </div>
      </div>
    </div>
    <div class="col-md-4">
      <div class="card shadow">
        <img src="https://images.unsplash.com/photo-1580273916550-e323be2ae537?w=300&h=200&fit=crop" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Card 3</h5>
          <p class="card-text">Responsive layout using grid system.</p>
          <button class="btn btn-danger" onclick="alert('Bootstrap Grid uses a 12-column layout that automatically adapts to all screen sizes.')">Explore</button>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="text-center mt-4">
  <button class="btn btn-primary" onclick="alert('Primary Button: Used for main actions like Submit, Save or Confirm.')">Primary</button>
  <button class="btn btn-secondary" onclick="alert('Secondary Button: Used for less important actions like Cancel, Back or Reset.')">Secondary</button>
  <button class="btn btn-warning" onclick="alert('Warning Button: Alerts the user to take caution before proceeding.')">Warning</button>
</div>

<div id="about" class="container mt-5">
  <h2 class="text-center mb-3">About Us</h2>
  <div class="row align-items-center">
    <div class="col-md-6">
      <p>We are a passionate team dedicated to showcasing the finest automobiles and luxury vehicles. Our goal is to bring the best automotive experiences to enthusiasts everywhere.</p>
    </div>
    <div class="col-md-6">
      <img src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?w=600&h=300&fit=crop" class="img-fluid rounded shadow">
    </div>
  </div>
</div>

<div id="contact" class="container mt-5 mb-5">
  <h2 class="text-center mb-3">Contact Us</h2>
  <div class="row justify-content-center">
    <div class="col-md-6">
      <input type="text" class="form-control mb-2" placeholder="Your Name">
      <input type="email" class="form-control mb-2" placeholder="Your Email">
      <textarea class="form-control mb-2" rows="3" placeholder="Your Message"></textarea>
      <button class="btn btn-dark w-100" onclick="alert('Message Sent! We will get back to you within 24 hours.')">Send Message</button>
    </div>
  </div>
</div>

<footer class="bg-dark text-white text-center p-3 mt-3">
    My Luxurious Vehicle's Webpage for Practical 12
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>