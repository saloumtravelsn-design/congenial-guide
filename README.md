<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Saloum Travel</title>
  <meta name="description" content="Saloum Travel - Conseil, orientation et accompagnement pour études, démarches administratives et voyages internationaux.">
  <meta name="keywords" content="Saloum Travel, études à l’étranger, Campus France, Parcoursup, orientation, visas, voyages">
  <meta name="author" content="Saloum Travel">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Saloum Travel</h1>
    <nav>
      <a href="#accueil" data-fr="Accueil" data-en="Home">Accueil</a>
      <a href="#services" data-fr="Services" data-en="Services">Services</a>
      <a href="#equipe" data-fr="Équipe" data-en="Team">Équipe</a>
      <a href="#contact" data-fr="Contact" data-en="Contact">Contact</a>
    </nav>
    <button class="lang-switch" onclick="switchLang()" aria-label="Changer la langue">EN</button>
  </header>

  <main>
    <section id="accueil">
      <h2 data-fr="Bienvenue chez Saloum Travel" data-en="Welcome to Saloum Travel">
        Bienvenue chez Saloum Travel
      </h2>
      <p data-fr="Cabinet de conseil, d'orientation et d'accompagnement de démarches administratives et voyages internationaux." 
         data-en="We support students in their study choices, administrative procedures, and international travel.">
        Cabinet de conseil, d'orientation et d'accompagnement de démarches administratives et voyages internationaux.
      </p>
    </section>

    <section id="services">
      <h2 data-fr="Nos Services" data-en="Our Services">Nos Services</h2>
      <p data-fr="Nous guidons les étudiants dans le choix de leur formation, les démarches administratives et l’aventure internationale. Orientation, visas, hébergement et voyages : nous accompagnons chaque année les étudiants pour transformer leurs projets en réussites concrètes, en France via les préinscriptions Campus France et Parcoursup. De l’inscription à l’installation, nous prenons en charge toutes les étapes pour que votre expérience internationale soit sereine et enrichissante. Nous organisons vos voyages et séjours à l’étranger, réservons vos billets et hôtels, et assistons votre installation. Tous nos services sont pensés pour simplifier la vie des étudiants et leur permettre de profiter pleinement de leur expérience internationale, en toute sécurité et avec sérénité." 
         data-en="We guide students in choosing their studies, administrative procedures, and international adventures. Orientation, visas, accommodation, and travel: we support each student in turning their projects into concrete success, in France and abroad. From registration to settling in, we take care of every step so that your international experience is smooth and enriching. We organize your trips and stays abroad, book your flights and hotels, and assist with your relocation. All our services are designed to simplify students' lives and allow them to fully enjoy their international experience safely and confidently.">
        Nous guidons les étudiants dans le choix de leur formation, les démarches administratives et l’aventure internationale. Orientation, visas, hébergement et voyages : nous accompagnons chaque année les étudiants pour transformer leurs projets en réussites concrètes, en France via les préinscriptions Campus France et Parcoursup. De l’inscription à l’installation, nous prenons en charge toutes les étapes pour que votre expérience internationale soit sereine et enrichissante. Nous organisons vos voyages et séjours à l’étranger, réservons vos billets et hôtels, et assistons votre installation. Tous nos services sont pensés pour simplifier la vie des étudiants et leur permettre de profiter pleinement de leur expérience internationale, en toute sécurité et avec sérénité.
      </p>

      <h3 data-fr="Nos Slogans" data-en="Our Slogans">Nos Slogans</h3>
      <ul>
        <li data-fr="« Étudiez, voyagez, réussissez ! »" data-en="“Study, travel, succeed!”">« Étudiez, voyagez, réussissez ! »</li>
        <li data-fr="« Étudier à l’étranger n’a jamais été aussi simple »" data-en="“Studying abroad has never been easier”">« Étudier à l’étranger n’a jamais été aussi simple »</li>
        <li data-fr="« Étudier partout, réussir toujours »" data-en="“Study everywhere, succeed always”">« Étudier partout, réussir toujours »</li>
        <li data-fr="« Le monde vous attend, nous vous guidons »" data-en="“The world awaits you, we guide you”">« Le monde vous attend, nous vous guidons »</li>
        <li data-fr="« De l’inscription au départ, on s’occupe de tout »" data-en="“From registration to departure, we take care of everything”">« De l’inscription au départ, on s’occupe de tout »</li>
        <li data-fr="« Formations, visas, voyages… simplifiés ! »" data-en="“Training, visas, travel… simplified!”">« Formations, visas, voyages… simplifiés ! »</li>
        <li data-fr="« Votre aventure internationale commence ici »" data-en="“Your international adventure starts here”">« Votre aventure internationale commence ici »</li>
      </ul>
    </section>

    <section id="equipe">
      <h2 data-fr="Notre Équipe" data-en="Our Team">Notre Équipe</h2>
      <div class="team">
        <div><strong>Khalifa Ababacar Cisse</strong><br><span data-fr="Président Directeur Général et Représentant en France" data-en="CEO and Representative in France">Président Directeur Général</span></div>
        <div><strong>Bada Bèye</strong><br><span data-fr="Conseil et orientation sur le parcours d'études" data-en="Advice and guidance on the study path">Conseil et orientation sur le parcours d'études</span></div>
        <div><strong>Abdoulaye Seck</strong><br><span data-fr="Chargé Relations Clients Sénégal" data-en="Senegal Client Relations">Chargé Relations Clients Sénégal</span></div>
      </div>
    </section>

    <section id="contact">
      <h2 data-fr="Contactez-nous" data-en="Contact Us">Contactez-nous</h2>
      <p>
        <strong>Adresse France :</strong> 7 rue du Lin, 35510 Cesson-Sévigné<br>
        <strong>Adresse Sénégal :</strong> Keur Mbaye Fall Cité Poste Dakar<br>
        <strong>Email :</strong> saloumtravel.sn@gmail.com<br>
        <strong>Tél. France :</strong> +33 (0)6 51 45 98 71<br>
        <strong>Tél. Sénégal :</strong> +221 70 467 40 01
      </p>
      <form id="contactForm" action="https://formspree.io/f/xxxxxxx" method="POST">
        <label for="name" data-fr="Nom" data-en="Name">Nom</label>
        <input type="text" id="name" name="name" placeholder="Votre nom / Your name" required data-fr="Votre nom" data-en="Your name">

        <label for="email" data-fr="Email" data-en="Email">Email</label>
        <input type="email" id="email" name="email" placeholder="Votre email / Your email" data-fr="Votre email" data-en="Your email">

        <label for="numero" data-fr="Numéro" data-en="Number">Numéro</label>
        <input type="tel" id="numero" name="numero" placeholder="Votre numéro / Your number" data-fr="Votre numéro" data-en="Your number">

        <label for="message" data-fr="Message" data-en="Message">Message</label>
        <textarea id="message" name="message" rows="5" placeholder="Votre message / Your message" required data-fr="Votre message" data-en="Your message"></textarea>

        <button type="submit" data-fr="Envoyer" data-en="Send">Envoyer</button>
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 Saloum Travel - Tous droits réservés</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
