# Valentine-proposal-
Will you be my Valentine? 💕
HTML:
<div id="popup">
  <p>Will you be my Valentine?</p>
  <button onclick="yes()">Yes</button>
  <button id="no" onmouseover="moveNo()">No</button>
</div>

JS:
function moveNo() {
  document.getElementById('no').style.position = 'absolute';
  document.getElementById('no').style.left = Math.random() * window.innerWidth + 'px';
  document.getElementById('no').style.top = Math.random() * window.innerHeight + 'px';
}
function yes() { alert('Yay!'); }
