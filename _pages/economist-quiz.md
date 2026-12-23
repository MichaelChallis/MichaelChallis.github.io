---
layout: academic
title: "What Type of Economist Should I Be?"
permalink: /economist-quiz/
---

<div class="economist-quiz-page">
  <section class="economist-quiz-hero">
    <p>
      When friends hear me talk about applied microeconomists or development economists,
      they sometimes ask, “What type of economist would I be?” I made this very silly quiz to find out.
    </p>
    <p>
      Choose the answer that sounds most like you. When you are done, the quiz will match you with an economist type,
      a famous economist fit, and a short result blurb about your seminar instincts.
    </p>
  </section>

  <form id="economist-quiz" class="economist-quiz" novalidate>
    <div id="economist-quiz-questions"></div>

    <div class="economist-quiz-actions">
      <button type="submit" class="btn btn--primary economist-quiz-submit">Get my result</button>
      <p id="economist-quiz-message" class="economist-quiz-message" role="alert" aria-live="polite"></p>
    </div>
  </form>

  <section id="economist-quiz-result" class="economist-result" aria-live="polite" hidden></section>
</div>

<script>
  (function () {
    const outcomeOrder = [
      "development",
      "appliedMicro",
      "theory",
      "behavioral",
      "politicalEconomy",
      "labor",
      "history",
      "io",
      "econometrics",
      "macro",
      "finance"
    ];

    const quizResults = {
      development: {
        label: "Development",
        famousEconomist: "Esther Duflo",
        blurb: "You want economics to answer big, important questions, but you still care whether the design can survive a hostile seminar. You are drawn to mechanisms, real-world institutions, and conversations outside academia. Your instinct is: “This question matters — now how do we identify it?”"
      },
      appliedMicro: {
        label: "Applied Micro",
        famousEconomist: "Joshua Angrist",
        blurb: "You like narrow questions that can be answered cleanly. You trust research when the empirical design is sharp, the data are credible, and someone can explain exactly what variation is doing the work. Your seminar question is probably: “Is this identified?”"
      },
      theory: {
        label: "Theory",
        famousEconomist: "Kenneth Arrow",
        blurb: "You like clean logic, precise assumptions, and arguments that hold together from first principles. You are drawn to puzzles, models, strategic interaction, and the beauty of a result that feels inevitable once it is written down. Your instinct is to ask: “What is the structure underneath this?”"
      },
      behavioral: {
        label: "Behavioral",
        famousEconomist: "Richard Thaler",
        blurb: "You think the most interesting economics starts when people stop behaving like perfectly rational agents. You like mechanisms, psychology, interpretation, and settings where human quirks actually matter. You are open to ideas from outside the standard economics toolkit."
      },
      politicalEconomy: {
        label: "Political Economy",
        famousEconomist: "Daron Acemoglu",
        blurb: "You are interested in power, institutions, incentives, and why societies choose the policies they do. You like big questions, mechanisms, and long conversations about politics, history, or institutions. Your instinct is to ask how economic outcomes are shaped by rules, conflict, and authority."
      },
      labor: {
        label: "Labor",
        famousEconomist: "David Card",
        blurb: "You are empirical, practical, and slightly ruthless about whether something counts as economics. You like data, identification, human behavior in markets, and seminar arguments where someone is quietly — or loudly — disagreeing with the speaker."
      },
      history: {
        label: "History",
        famousEconomist: "Douglass North",
        blurb: "You think economics makes more sense when it is put in historical context. You are drawn to institutions, long-run change, political order, and the question of why economies develop along different paths. You do not want history as decoration; you want history as evidence about how institutions shape economic life."
      },
      io: {
        label: "Industrial Organization",
        famousEconomist: "Jean Tirole",
        blurb: "You like strategic behavior, firms, markets, and welfare. You are the person asking whether the incentives have been modeled properly and whether the benchmark makes sense. Your brain is happiest when market structure and strategic interaction are both on the table."
      },
      econometrics: {
        label: "Econometrics",
        famousEconomist: "Guido Imbens",
        blurb: "You want precision, structure, and clean answers. You trust airtight logic, careful measurement, and designs that make the identifying variation explicit. You are not necessarily impressed by a big question unless the method can actually answer it."
      },
      macro: {
        label: "Macro",
        famousEconomist: "Olivier Blanchard",
        blurb: "You are comfortable with big questions: growth, crises, inflation, policy, welfare, and the whole economy at once. You accept that answers may be incomplete, but you still want a model that clarifies the tradeoffs. Central banker energy."
      },
      finance: {
        label: "Finance",
        famousEconomist: "Eugene Fama",
        blurb: "You are interested in risk, incentives, markets, and how information gets priced. You like questions where theory, data, and real-world stakes meet directly. You probably enjoy settings where small assumptions can have large consequences for valuation, behavior, and welfare."
      }
    };

    const quizQuestions = [
      {
        id: "question-1",
        prompt: "Which would you rather do?",
        answers: [
          {
            label: "A",
            text: "Ask a big, important question, even if the answer is necessarily incomplete.",
            scores: { development: 3, behavioral: 1, politicalEconomy: 2, labor: 1, history: 2, macro: 3, finance: 1 }
          },
          {
            label: "B",
            text: "Ask a narrower question and answer it precisely.",
            scores: { appliedMicro: 3, theory: 2, behavioral: 1, labor: 1, io: 2, econometrics: 3, finance: 1 }
          }
        ]
      },
      {
        id: "question-2",
        prompt: "What makes you trust a result?",
        answers: [
          {
            label: "A",
            text: "The logic is airtight.",
            scores: { theory: 3, politicalEconomy: 2, io: 2, econometrics: 3, macro: 1, finance: 3 }
          },
          {
            label: "B",
            text: "The identification strategy survives a hostile seminar.",
            scores: { development: 3, appliedMicro: 3, behavioral: 3, labor: 3, history: 2, macro: 1 }
          }
        ]
      },
      {
        id: "question-3",
        prompt: "If economics disappeared tomorrow, what would you become?",
        answers: [
          { label: "A", text: "A consultant", scores: { appliedMicro: 3 } },
          { label: "B", text: "A journalist", scores: { history: 3 } },
          { label: "C", text: "A recruiter", scores: { labor: 3 } },
          { label: "D", text: "An investment banker", scores: { finance: 3 } },
          { label: "E", text: "A diplomat", scores: { politicalEconomy: 3 } },
          { label: "F", text: "Another job?!? Who else will pay me to solve puzzles?", scores: { theory: 3 } },
          { label: "G", text: "A mergers-and-acquisitions lawyer", scores: { io: 3 } },
          { label: "H", text: "A central banker", scores: { macro: 3 } },
          { label: "I", text: "A psychological counselor", scores: { behavioral: 3 } },
          { label: "J", text: "A quantitative researcher", scores: { econometrics: 3 } }
        ]
      },
      {
        id: "question-4",
        prompt: "What is your favorite type of seminar question?",
        answers: [
          { label: "A", text: "“Is this identified?”", scores: { appliedMicro: 3, labor: 2, econometrics: 3 } },
          { label: "B", text: "“What is the mechanism?”", scores: { development: 3, theory: 3, behavioral: 3, politicalEconomy: 3 } },
          { label: "C", text: "“Can you microfound that?”", scores: { io: 3 } },
          { label: "D", text: "“What is the welfare implication?”", scores: { macro: 3, finance: 3 } },
          { label: "E", text: "“How is this economics?”", scores: { development: 1, appliedMicro: 1, labor: 2, io: 1, macro: 1, finance: 1 } },
          { label: "F", text: "“Do you have qualitative evidence?”", scores: { history: 3 } }
        ]
      },
      {
        id: "question-5",
        prompt: "What is your ideal desk setup for getting work done?",
        answers: [
          { label: "A", text: "A clean desk, one notebook, one pen, no distractions.", scores: { theory: 1, econometrics: 3 } },
          { label: "B", text: "Two monitors, 47 tabs, Stata/R/Python open, and a half-finished coffee.", scores: { development: 1, appliedMicro: 2, politicalEconomy: 1, labor: 3, macro: 2, finance: 3 } },
          { label: "C", text: "A whiteboard covered in equations that no one is allowed to erase.", scores: { theory: 2, io: 1, macro: 1 } },
          { label: "D", text: "A messy pile of books, papers, historical documents, and handwritten notes.", scores: { politicalEconomy: 2, history: 3 } },
          { label: "E", text: "A café table, laptop, headphones, and the illusion that this counts as work-life balance.", scores: { behavioral: 3 } },
          { label: "F", text: "A spreadsheet, a calendar, and a terrifyingly organized to-do list.", scores: { development: 2, appliedMicro: 1, io: 2 } }
        ]
      },
      {
        id: "question-6",
        prompt: "Where do you do your best thinking?",
        answers: [
          { label: "A", text: "At the desk, after three uninterrupted hours.", scores: { io: 3, econometrics: 2, macro: 2, finance: 3 } },
          { label: "B", text: "On a walk, when you are supposed to be doing something else.", scores: { politicalEconomy: 1, history: 3, macro: 1 } },
          { label: "C", text: "In the shower, where the perfect idea briefly appears and then disappears forever.", scores: { behavioral: 1 } },
          { label: "D", text: "During seminars, but only because you are quietly (or loudly) disagreeing with the speaker.", scores: { appliedMicro: 2, politicalEconomy: 2, labor: 3 } },
          { label: "E", text: "While talking to people outside academia.", scores: { development: 3, behavioral: 2 } },
          { label: "F", text: "In front of a whiteboard with someone who also thinks this is fun.", scores: { theory: 3, econometrics: 1 } }
        ]
      },
      {
        id: "question-7",
        prompt: "What kind of referee are you?",
        answers: [
          { label: "A", text: "“The question is important, but the design does not answer it.”", scores: { appliedMicro: 3, theory: 3 } },
          { label: "B", text: "“I enjoyed the paper, but I have concerns about interpretation.”", scores: { development: 3 } },
          { label: "C", text: "“The model is elegant, but the economics is unclear.”", scores: { macro: 3 } },
          { label: "D", text: "“The paper would benefit from a clearer welfare benchmark.”", scores: { io: 3 } },
          { label: "E", text: "“The setting is fascinating, but the contribution needs sharpening.”", scores: { behavioral: 3, history: 3, finance: 3 } },
          { label: "F", text: "“I have 19 comments, most of which are minor.”", scores: {} },
          { label: "G", text: "“This is not economics.”", scores: { labor: 3 } },
          { label: "H", text: "“I am trying very hard to be nice.”", scores: { politicalEconomy: 3, econometrics: 3 } }
        ]
      },
      {
        id: "question-8",
        prompt: "At a conference dinner, what are you most likely doing?",
        answers: [
          { label: "A", text: "Asking someone about their data.", scores: { appliedMicro: 3 } },
          { label: "B", text: "Debating whether the mechanism is plausible.", scores: { development: 3 } },
          { label: "C", text: "Explaining a model on a napkin.", scores: { theory: 3 } },
          { label: "D", text: "Quietly networking with terrifying efficiency.", scores: { finance: 3 } },
          { label: "E", text: "Asking people what they are working on outside their main field.", scores: { behavioral: 3 } },
          { label: "F", text: "Having a long conversation about politics, history, or institutions.", scores: { politicalEconomy: 3, history: 3 } },
          { label: "G", text: "Escaping early because tomorrow’s session starts at 9.", scores: { labor: 3, io: 3, econometrics: 3 } },
          { label: "H", text: "Accidentally starting a new coauthored project.", scores: { macro: 3 } }
        ]
      }
    ];

    const form = document.getElementById("economist-quiz");
    const questionsContainer = document.getElementById("economist-quiz-questions");
    const message = document.getElementById("economist-quiz-message");
    const resultContainer = document.getElementById("economist-quiz-result");

    function escapeHtml(value) {
      return value.replace(/[&<>"]/g, function (character) {
        return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" }[character];
      });
    }

    function renderQuestions() {
      questionsContainer.innerHTML = quizQuestions.map(function (question, questionIndex) {
        const answers = question.answers.map(function (answer, answerIndex) {
          const inputId = question.id + "-" + answer.label.toLowerCase();

          return `
            <label class="economist-answer-card" for="${inputId}">
              <input type="radio" id="${inputId}" name="${question.id}" value="${answerIndex}" />
              <span class="economist-answer-text">${escapeHtml(answer.text)}</span>
            </label>
          `;
        }).join("");

        return `
          <fieldset class="economist-question-card">
            <legend>
              <span class="economist-question-number">Question ${questionIndex + 1}</span>
              ${escapeHtml(question.prompt)}
            </legend>
            <div class="economist-answer-grid">${answers}</div>
          </fieldset>
        `;
      }).join("");
    }

    function getSelectedAnswers() {
      return quizQuestions.map(function (question) {
        const selected = form.querySelector(`input[name="${question.id}"]:checked`);
        return selected ? question.answers[Number(selected.value)] : null;
      });
    }

    function scoreAnswers(selectedAnswers) {
      const totals = outcomeOrder.reduce(function (scores, outcome) {
        scores[outcome] = 0;
        return scores;
      }, {});

      selectedAnswers.forEach(function (answer) {
        Object.keys(answer.scores).forEach(function (outcome) {
          if (Object.prototype.hasOwnProperty.call(totals, outcome)) {
            totals[outcome] += answer.scores[outcome] || 0;
          }
        });
      });

      return totals;
    }

    function chooseWinner(totals) {
      return outcomeOrder.reduce(function (winner, outcome) {
        return totals[outcome] > totals[winner] ? outcome : winner;
      }, outcomeOrder[0]);
    }

    function showResult(outcome) {
      const result = quizResults[outcome];
      const shareUrl = window.location.href.split("#")[0];
      const shareText = `I got ${result.label} on the What Type of Economist Should I Be? quiz.`;
      const encodedShareText = encodeURIComponent(shareText);
      const encodedShareUrl = encodeURIComponent(shareUrl);

      resultContainer.innerHTML = `
        <div class="economist-result-card">
          <p class="economist-result-label">Your economist type is</p>
          <h2>${escapeHtml(result.label)}</h2>
          <dl class="economist-result-details">
            <div>
              <dt>Famous economist fit</dt>
              <dd>${escapeHtml(result.famousEconomist)}</dd>
            </div>
            <div>
              <dt>Why it fits</dt>
              <dd>${escapeHtml(result.blurb)}</dd>
            </div>
          </dl>
          <div class="economist-share" aria-label="Share your quiz result">
            <p class="economist-share-title">Share your result</p>
            <div class="economist-share-actions">
              <a class="btn economist-share-link" href="https://twitter.com/intent/tweet?text=${encodedShareText}&url=${encodedShareUrl}" target="_blank" rel="noopener noreferrer">Share on X</a>
              <a class="btn economist-share-link" href="https://www.facebook.com/sharer/sharer.php?u=${encodedShareUrl}" target="_blank" rel="noopener noreferrer">Share on Facebook</a>
              <a class="btn economist-share-link" href="https://www.linkedin.com/sharing/share-offsite/?url=${encodedShareUrl}" target="_blank" rel="noopener noreferrer">Share on LinkedIn</a>
            </div>
          </div>
          <button type="button" class="btn btn--primary economist-retake">Retake quiz</button>
        </div>
      `;
      resultContainer.hidden = false;

      resultContainer.querySelector(".economist-retake").addEventListener("click", function () {
        form.reset();
        resultContainer.hidden = true;
        resultContainer.innerHTML = "";
        message.textContent = "";
        form.scrollIntoView({ behavior: "smooth", block: "start" });
      });
      resultContainer.scrollIntoView({ behavior: "smooth", block: "start" });
    }

    form.addEventListener("submit", function (event) {
      event.preventDefault();

      const selectedAnswers = getSelectedAnswers();

      if (selectedAnswers.some(function (answer) { return answer === null; })) {
        message.textContent = "Please answer every question before getting your result.";
        resultContainer.hidden = true;
        return;
      }

      const totals = scoreAnswers(selectedAnswers);
      const winner = chooseWinner(totals);

      message.textContent = "";
      showResult(winner);
    });

    renderQuestions();
  })();
</script>
