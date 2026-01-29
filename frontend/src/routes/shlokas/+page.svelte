<script>
  import "../../app.css";

  const shlokas = [
    {
      verse: "कर्मण्येवाधिकारस्ते मा फलेषु कदाचन ।",
      meaning: "You have the right to perform your actions, but never to the fruits thereof.",
      source: "Bhagavad Gita 2.47"
    },
    {
      verse: "यदा यदा हि धर्मस्य ग्लानिर्भवति भारत ।",
      meaning: "Whenever righteousness declines, I manifest Myself to restore dharma.",
      source: "Bhagavad Gita 4.7"
    },
    {
      verse: "योगस्थः कुरु कर्माणि सङ्गं त्यक्त्वा धनञ्जय ।",
      meaning: "Perform your actions established in yoga, O Dhananjaya, abandoning attachment.",
      source: "Bhagavad Gita 2.48"
    },
    {
      verse: "अहिंसा परमो धर्मः ।",
      meaning: "Non-violence is the highest virtue.",
      source: "Mahabharata 18.116.37"
    },
    {
      verse: "सर्वधर्मान् परित्यज्य मामेकं शरणं व्रज ।",
      meaning: "Abandon all duties and surrender unto Me alone.",
      source: "Bhagavad Gita 18.66"
    },
    {
      verse: "विद्या विनयसम्पन्ने ब्राह्मणे गवि हस्तिनि ।",
      meaning: "The humble sage sees with equal vision a learned Brahmana, a cow, an elephant, and even a dog.",
      source: "Bhagavad Gita 5.18"
    },
    {
      verse: "न जायते म्रियते वा कदाचिन् ।",
      meaning: "The soul is neither born, nor does it ever die.",
      source: "Bhagavad Gita 2.20"
    },
    {
      verse: "उद्धरेदात्मनात्मानं नात्मानमवसादयेत् ।",
      meaning: "Let a man raise himself by his own self; let him not debase himself.",
      source: "Bhagavad Gita 6.5"
    },
    {
      verse: "तस्मादसक्तः सततं कार्यं कर्म समाचर ।",
      meaning: "Therefore, without attachment, perform your duty constantly.",
      source: "Bhagavad Gita 3.19"
    },
    {
      verse: "श्रद्धावान् लभते ज्ञानं ।",
      meaning: "The faithful attain spiritual wisdom.",
      source: "Bhagavad Gita 4.39"
    },
    {
      verse: "ममैवांशो जीवलोके जीवभूतः सनातनः ।",
      meaning: "The living beings in this world are My eternal fragments.",
      source: "Bhagavad Gita 15.7"
    },
    {
      verse: "यथा दीपो निवातस्थो नेङ्गते सोपमा स्मृता ।",
      meaning: "As a lamp in a windless place does not flicker — that is the yogi’s mind.",
      source: "Bhagavad Gita 6.19"
    },
    {
      verse: "न हि ज्ञानेन सदृशं पवित्रमिह विद्यते ।",
      meaning: "There is nothing so purifying as knowledge.",
      source: "Bhagavad Gita 4.38"
    },
    {
      verse: "अनन्याश्चिन्तयन्तो मां ये जनाः पर्युपासते ।",
      meaning: "Those who worship Me with devotion — I carry what they lack and preserve what they have.",
      source: "Bhagavad Gita 9.22"
    },
    {
      verse: "क्षिप्रं भवति धर्मात्मा शश्वच्छान्तिं निगच्छति ।",
      meaning: "Even if the most sinful worships Me with devotion, he is soon righteous.",
      source: "Bhagavad Gita 9.31"
    },
    {
      verse: "अपाने जुह्वति प्राणं प्राणेऽपानं तथापरे ।",
      meaning: "Some offer the outgoing breath into the incoming — this is the discipline of pranayama.",
      source: "Bhagavad Gita 4.29"
    },
    {
      verse: "यः पश्यति स पश्यति ।",
      meaning: "He truly sees who sees the same Lord present in all beings.",
      source: "Bhagavad Gita 13.27"
    },
    {
      verse: "आत्मा वा अरे द्रष्टव्यः श्रोतव्यो मन्तव्यो निदिध्यासितव्यः ।",
      meaning: "The Self, my dear, must be seen, heard, reflected upon, and meditated upon.",
      source: "Brihadaranyaka Upanishad 2.4.5"
    },
    {
      verse: "सत्यं वद, धर्मं चर ।",
      meaning: "Speak the truth, follow dharma.",
      source: "Taittiriya Upanishad 1.11.1"
    },
    {
      verse: "ॐ पूर्णमदः पूर्णमिदं पूर्णात् पूर्णमुदच्यते ।",
      meaning: "That is whole, this is whole; from the whole arises the whole.",
      source: "Isha Upanishad Invocation"
    }
  ];
</script>

<section class="flex flex-col items-center justify-center text-center px-6 py-12 h-screen overflow-y-scroll scrollbar-thin scrollbar-thumb-[#e97814]/60 scrollbar-track-transparent">
  <h1 class="text-3xl font-heading text-[#e97814] mb-6 sticky top-0 bg-[#fffaf3]/90 backdrop-blur-md py-3 w-full">
    📜 Sacred Shlokas Library
  </h1>

  <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3 w-full max-w-6xl mb-10">
    {#each shlokas as s}
      <div class="bg-[#fff5eb] rounded-xl shadow-md p-6 border border-[#e7c091] hover:shadow-xl hover:bg-[#ffe6c6] transition duration-300">
        <div class="text-[#b3541e] font-semibold text-xl mb-3 font-sanskrit">{s.verse}</div>
        <div class="text-[#6b3f1f] italic mb-2">{s.meaning}</div>
        <div class="text-[#8c6b3e] text-sm">{s.source}</div>
      </div>
    {/each}
  </div>
</section>
