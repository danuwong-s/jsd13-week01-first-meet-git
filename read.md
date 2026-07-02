<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML Tags Demo</title>
</head>
<body>

  <header>
    <h1>HTML Tags Demo</h1>
    <p>A beginner-friendly showcase of commonly used <strong>HTML</strong> elements.</p>
    <nav>
      <ul>
        <li><a href="#text">Text</a></li>
        <li><a href="#lists">Lists</a></li>
        <li><a href="#media">Links &amp; Media</a></li>
        <li><a href="#table">Table</a></li>
        <li><a href="#form">Form</a></li>
      </ul>
    </nav>
  </header>

  <hr>

  <main>

    <section id="text">
      <h2>Text Content</h2>

      <h3>Headings</h3>
      <h1>Heading 1</h1>
      <h2>Heading 2</h2>
      <h3>Heading 3</h3>
      <h4>Heading 4</h4>
      <h5>Heading 5</h5>
      <h6>Heading 6</h6>

      <h3>Paragraphs &amp; Inline</h3>
      <p>This is a standard paragraph. It contains a mix of inline elements like <strong>strong</strong>, <em>emphasis</em>, <small>small text</small>, and <code>inline code</code>.</p>
      <p>Line breaks<br>are made with <code>&lt;br&gt;</code>.</p>

      <hr>

      <h3>Blockquote &amp; Pre</h3>
      <blockquote>
        <p>"The best way to learn HTML is to build things with it." — <em>Someone wise</em></p>
      </blockquote>

      <pre>
&lt;!DOCTYPE html&gt;
&lt;html&gt;
  &lt;head&gt;
    &lt;title&gt;Hello&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;p&gt;Hello, World!&lt;/p&gt;
  &lt;/body&gt;
&lt;/html&gt;
      </pre>
    </section>

    <hr>

    <section id="lists">
      <h2>Lists</h2>

      <h3>Ordered List</h3>
      <ol>
        <li>First item</li>
        <li>Second item</li>
        <li>Third item</li>
      </ol>

      <h3>Unordered List</h3>
      <ul>
        <li>Apples</li>
        <li>Bananas</li>
        <li>Cherries</li>
      </ul>

      <h3>Description List</h3>
      <dl>
        <dt>HTML</dt>
        <dd>HyperText Markup Language — the standard language for web pages.</dd>
        <dt>CSS</dt>
        <dd>Cascading Style Sheets — used to style HTML content.</dd>
      </dl>
    </section>

    <hr>

    <section id="media">
      <h2>Links &amp; Media</h2>

      <h3>Links</h3>
      <p>Visit <a href="https://developer.mozilla.org/en-US/docs/Web/HTML" target="_blank">MDN HTML docs</a> to learn more.</p>

      <h3>Images</h3>
      <figure>
        <img src="https://via.placeholder.com/400x200" alt="Placeholder image showing a 400 by 200 rectangle">
        <figcaption>A placeholder image with descriptive alt text.</figcaption>
      </figure>

      <h3>Audio &amp; Video</h3>
      <figure>
        <figcaption>Sample audio player:</figcaption>
        <audio controls src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3">
          Your browser does not support the audio element.
        </audio>
      </figure>

      <figure>
        <figcaption>Sample video player:</figcaption>
        <video controls width="400" src="https://www.w3schools.com/html/mov_bbb.mp4">
          Your browser does not support the video element.
        </video>
      </figure>
    </section>


    <section id="table">
      <h2>Table</h2>

      <table>
        <caption>Programming Languages Comparison</caption>
        <thead>
          <tr>
            <th>Language</th>
            <th>Use Case</th>
            <th>Paradigm</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>HTML</td>
            <td>Web structure</td>
            <td>Markup</td>
          </tr>
          <tr>
            <td>CSS</td>
            <td>Web styling</td>
            <td>Stylesheet</td>
          </tr>
          <tr>
            <td>JavaScript</td>
            <td>Web interactivity</td>
            <td>Scripting</td>
          </tr>
        </tbody>
      </table>
    </section>

    <hr>

    <section id="form">
      <h2>Form</h2>

      <form action="#" method="get">
        <fieldset>
          <legend>Contact Information</legend>

          <p>
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" placeholder="Your name">
          </p>

          <p>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" placeholder="you@example.com">
          </p>

          <p>
            <label for="topic">Topic:</label>
            <select id="topic" name="topic">
              <option value="">Select a topic</option>
              <option value="html">HTML</option>
              <option value="css">CSS</option>
              <option value="js">JavaScript</option>
            </select>
          </p>

          <p>
            <label for="message">Message:</label><br>
            <textarea id="message" name="message" rows="4" cols="40" placeholder="Write your message here..."></textarea>
          </p>

          <p>
            <button type="submit">Send</button>
            <button type="reset">Reset</button>
          </p>
        </fieldset>
      </form>
    </section>

    <aside>
      <h3>Did You Know?</h3>
      <p>The <code>&lt;aside&gt;</code> element represents content indirectly related to the main content — like side notes or tips.</p>
    </aside>

  </main>

  <hr>

  <footer>
    <p><small>&copy; 2026 HTML Tags Demo. Built with only <strong>HTML</strong>.</small></p>
  </footer>

</body>
</html>
