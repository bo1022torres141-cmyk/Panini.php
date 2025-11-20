# Panini.php

<?php 
// Bo Torres
//CYB-201

$title = "Panini";
$artist = "Lil Nas";

$verses_count = 2;
$chorus_repeat = 2;

$nouns = ["Panini", "dream", "genie", "fans", "life", "streamin", "love", "meaning", "hand", "Benz", "fan", "demands"];
$verbs = ["be", "took", "wanting", "want", "wanted", "go", "tryna", "keep", "wished", "see", "lied", "say", "need", "used", "happened", "thrive", "get", "sit"];
$adjectives = ["meanie", "teeny", "big", "another", "upper"];

$intro = ["
Day-Day-Daytrip took it to ten (Hey)
"]; 

$verse1 = [
    "Ayy " . $nouns[0] . " don't you be a " . $adjectives[0],
    "Thought you wanted me to go up Why you tryna keep me " . $adjectives[1] . "?",
    "It's a " . $nouns[1] . ", he " . $verbs[6] . " it on a " . $nouns[2],
    "I got " . $nouns[3] . " finally,",
    "ain't you " . $verbs[2] . " them to see me?", "I",
];

$refrain = [
    "I thought you want this for my " . $nouns[4] . " for my life",
    "Said you " . $verbs[3] . " to " . $verbs[8] . " me thrive, you " . $verbs[9] . "."
]; 

$chorus = [
    "Just " . $verbs[10] . " to me what you " . $verbs[3] . " from me",
    "Just " . $verbs[10] . " to me what you " . $verbs[3] . " from me"
];


$verse2 = [
    "Ayy " . $nouns[0] . " don't you be a " . $adjectives[0],
    "Thought you " . $verbs[3] . " me to " . $verbs[4] . " up Why you " . $verbs[5] . " " . $verbs[6] . " me " . $adjectives[1] . "?",
    "Now they " . $verbs[11] . " me number one on " . $nouns[5] . ". Oh yeah you " . $verbs[13] . " to " . $nouns[6] . " So what happened, what's the " . $nouns[7],
    "I"
];


$refrain2 = [
    "I thought you want this for my " . $nouns[4] . " for my life",
    "Said you " . $verbs[3] . " to " . $verbs[8] . " me thrive, you " . $verbs[9] . "."
];

$verse3 = [
    "Now when it's all done, I get the " . $adjectives[4] . " hand, I need a big " . 
    $nouns[9] . " not another " . $nouns[10] . " But I still want you as a " . $nouns[10] . 
    " I'ma need to sit down, don't mean to make " . $nouns[11] . " But I need you to"
]; 

$chorus2 = [
    $verbs[10] . " to me what you " . $verbs[3] . " from me",
    "Just " . $verbs[10] . " to me what you " . $verbs[3] . " from me"
];

$outro = [
    "Day-Day-Daytrip took it to ten (Hey)"
]; 

?>


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title><?php echo $title; ?> - <?php echo $artist; ?></title>
  <style>
    body { font-family: Arial, sans-serif; background:#f9f9f9; color:#222; margin:2rem; }
    h1 { margin-bottom:0; }
    h2 { margin-top:1.5rem; color:#444; }
    .section { margin:1rem 0; padding:1rem; background:#fff; border:1px solid #ddd; border-radius:6px; }
    .line { margin:0.3rem 0; }
  </style>
</head>
<body>

  <h1><?php echo $title; ?></h1>
  <h3>By <?php echo $artist; ?></h3>

  <div class="section">
    <h2>Intro</h2>
    <?php foreach($intro as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Verse 1</h2>
    <?php foreach($verse1 as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Refrain</h2>
    <?php foreach($refrain as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Chorus</h2>
    <?php foreach($chorus as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Verse 2</h2>
    <?php foreach($verse2 as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Refrain 2</h2>
    <?php foreach($refrain2 as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Verse 3</h2>
    <?php foreach($verse3 as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Chorus 2</h2>
    <?php foreach($chorus2 as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

  <div class="section">
    <h2>Outro</h2>
    <?php foreach($outro as $line){ echo "<div class='line'>$line</div>"; } ?>
  </div>

</body>
</html>
