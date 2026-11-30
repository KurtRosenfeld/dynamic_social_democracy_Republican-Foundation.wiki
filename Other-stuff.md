## minor notes

### adapt library

### add Hans Vogel as NeoRev

### make Foreign relations cool

### allow for KPD splinters to join leftist SPD or SAPD

### allow for USPD revival instead of SAPD formation

### create Reichsliste and Bürgerliste for local elections

### add some kind of political compass or left right spectrum?



## achievement ideas

### Wann wir streiten Seit' and Seit' (The USPD controls every ministerial position)

### für Thälmann, Hitler, Papen

### Für LLL! (Liebknecht prussia-leader, Levi chancellor, Ledebour president)

### Das vierte L (Paul Levi returns to the KPD and becomes party leader)

### DNVP coalition in 1923 (Wo ist der Kaiser?)

### Stalin hat nichts falsch gemacht (The KPD's internal divisions break down because everything is fine in the USSR)

### Determinismus (everything happens according to history)

### Schmidt regelt das schon (Robert Schmidt occupies all ministries he can)

### Sozialdemokratische Einheitspartei Deutschlands (The SPD controls every ministry and rules with a majority in every Landtag)

### Diverse Demokratie (a different type of coalition rules in every Land)

### Almàn-Kabinett (every minister has a generic German name)

### Die Partei des Marxismus (the KPO has joined into the SPD and the KPD is not represented in the Reichstag)

### Ewige Prinzipien (The SPD has never joined a coalition with the DVP, never agreed to austerity, never tolerated Cuno and never fell below 35% worker support and prevents both Monarchism and Fascism from taking power)

### Sozialdemokraten (Have very friendly relations with the Nordics)

### Der Kapitän, der jedes Schiff verlässt (Breitscheid leaves the USPD as leader for the SPD, then leaves the SPD as leader for another party)

### Der gute Anschluss (Austria joins Germany because of Social Democratic governance)

### Katholische Dominanz (The Social Catholic Coalition holds at least 35 seats in the Reichsrat and a Social-Catholic Coalition is formed nationally)

### Der Sektenführer  (Have divine relations with the USPD while Ledebour is leader)

### Arbeiter, Bauern (Form two Social-Agrarian Coalitions while rural antisemitism is non-existant)

### Grüßt euch, Genossen! (Form the RFB, annex the KPD while joining the Comintern, have the left dominant and Ebert expelled instead of leaving on his own) // no way I am ever going to code that

### Welfenputsch (the DHP holds more seats in the Reichstag than the DDP)

### Waldeck, meine Heimat (The SPD forms a government in Waldeck)

### Die Frau und der Sozialismus (Women's rights are equal in practice [not just in law])

### Weimarer Verhältnisse (20 different parties hold seats in the Reichstag, Republican support is below 50%, inflation is rampant, the SPD has high internal dissent and cool or worse relations with all other parties)

### Abwarten, Siegen [Do nothing, win] (don't adopt an economic plan, don't increase the police, don't militarize the Reichsbanner and win anyways)

### Paris, meine Liebe (Paul Levi spends 10 years in France)

### Die Rote Fahne (The SPD takes part in a Revolution)

### Der Rote Zar der Partei (Otto Braun is elected party leader after the reformists have split)

### Einigkeit der Sozialdemokraten (The SPD forms a majority government with a left and a right splinter while a social democratic president is in power)

### Blaue Welle (A conventional right wing government rules every state while the SPD is part of a national coalition)


# gg

## This is the new way of displaying a landtag

on-display: {
  window.ParliamentData.renderParliament('meck_stre', document.getElementById('meck_stre_landtag'));
}


This is the post_event.scene stuff that doesn't work...

// hyperinflation
if (year <= 1923) {
if (Q.rathenau_dead) Q.inflation += 1;
if (Q.ruhr_occupied) Q.inflation += 1;
}

 // updating media

Q.anarchist_media = Math.round((Q.anarchist_media/total_media)*100);
Q.communist_media = Math.round((Q.communist_media/total_media)*100);
Q.socdem_media = Math.round((Q.socdem_media/total_media)*100);
Q.catholic_media = Math.round((Q.catholic_media/total_media)*100);
Q.liberal_media = Math.round((Q.liberal_media/total_media)*100);
Q.conservative_media = Math.round((Q.conservative_media/total_media)*100);
Q.monarchist_media = Math.round((Q.monarchist_media/total_media)*100);
Q.volkisch_media = Math.round((Q.volkisch_media/total_media)*100);

// alt (ok weird)

Q.anarchist_media = Math.round((Q.anarchist_media) * 10 / 10);

Q.communist_media = Math.round((Q.communist_media) * 10 / 10);

Q.socialist_media = Math.round((Q.socialist_media) * 10 / 10);

Q.catholic_media = Math.round((Q.catholic_media) * 10 / 10);

Q.liberal_media = Math.round((Q.liberal_media) * 10 / 10);

Q.conservative_media = Math.round((Q.conservative_media) * 10 / 10);

Q.monarchist_media = Math.round((Q.monarchist_media) * 10 / 10);

Q.volkisch_media = Math.round((Q.volkisch_media) * 10 / 10);



// leader update

if (Q.spd_party_leader_3 == "vacant" && spd_party_leaders_n >= 3) {
    spd_party_leaders_n -= 1;
}

if (Q.spd_party_leader_2 == "vacant" && spd_party_leaders_n >= 2) {
    spd_party_leaders_n -= 1;
    Q.spd_party_leader_2 = Q.spd_party_leader_3;
    Q.spd_party_leader_3 = "vacant";
}

if (Q.spd_party_leader_1 == "vacant" && spd_party_leaders_n >= 1) {
    spd_party_leaders_n -= 1;
    Q.spd_party_leader_1 = Q.spd_party_leader_2;
    Q.spd_party_leader_2 = "vacant";




// remember

# Weimar Coalitions
              ('was_in_weimar_coalition_prussia = 1', 'former_prussia_gov = "Weimar"'),
              ('was_in_weimar_coalition_prussia == 1', 'former_prussia_gov == "Weimar"'),
              ('in_weimar_coalition_prussia = 1', 'prussia_gov = "Weimar"'),
              ('in_weimar_coalition_prussia == 1', 'prussia_gov == "Weimar"'),
              ('in_weimar_coalition_prussia', 'prussia_gov == "Weimar"'),
              ('was_in_weimar_coalition_prussia', 'former_prussia_gov == "Weimar"'),

              # Grand Coalitions
              ('was_in_grand_coalition_prussia = 1', 'former_prussia_gov = "Grand"'),
              ('was_in_grand_coalition_prussia == 1', 'former_prussia_gov == "Grand"'),
              ('in_grand_coalition_prussia = 1', 'prussia_gov = "Grand"'),
              ('in_grand_coalition_prussia == 1', 'prussia_gov == "Grand"'),
              ('in_grand_coalition_prussia', 'prussia_gov == "Grand"'),
              ('was_in_grand_coalition_prussia', 'former_prussia_gov == "Grand"'),

              # SocLib Coalitions
              ('was_in_social_liberal_coalition_prussia = 1', 'former_prussia_gov = "Social-Liberal"'),
              ('was_in_social_liberal_coalition_prussia == 1', 'former_prussia_gov == "Social-Liberal"'),
              ('in_social_liberal_coalition_prussia = 1', 'prussia_gov = "Social-Liberal"'),
              ('in_social_liberal_coalition_prussia == 1', 'prussia_gov == "Social-Liberal"'),
              ('in_social_liberal_coalition_prussia', 'prussia_gov == "Social-Liberal"'),
              ('was_in_social_liberal_coalition_prussia', 'former_prussia_gov == "Social-Liberal"'),

              # SocCath Coalitions
              ('was_in_social_catholic_coalition_prussia = 1', 'former_prussia_gov = "Social-Catholic"'),
              ('was_in_social_catholic_coalition_prussia == 1', 'former_prussia_gov == "Social-Catholic"'),
              ('in_social_catholic_coalition_prussia = 1', 'prussia_gov = "Social-Catholic"'),
              ('in_social_catholic_coalition_prussia == 1', 'prussia_gov == "Social-Catholic"'),
              ('was_in_social_catholic_coalition_prussia', 'former_prussia_gov == "Social-Catholic"'),
              ('in_social_catholic_coalition_prussia', 'prussia_gov == "Social-Catholic"'),

              # Bourgeois Coalitions
              ('was_in_center_right_coalition_prussia = 1', 'former_prussia_gov = "Bourgeois"'),
              ('was_in_center_right_coalition_prussia == 1', 'former_prussia_gov == "Bourgeois"'),
              ('in_center_right_coalition_prussia = 1', 'prussia_gov = "Bourgeois"'),
              ('in_center_right_coalition_prussia == 1', 'prussia_gov == "Bourgeois"'),
              ('was_in_center_right_coalition_prussia', 'former_prussia_gov == "Bourgeois"'),
              ('in_center_right_coalition_prussia', 'prussia_gov == "Bourgeois"'),

              # Right Coalitions
              ('was_in_right_coalition_prussia = 1', 'former_prussia_gov = "Right"'),
              ('was_in_right_coalition_prussia == 1', 'former_prussia_gov == "Right"'),
              ('in_right_coalition_prussia = 1', 'prussia_gov = "Right"'),
              ('in_right_coalition_prussia == 1', 'prussia_gov == "Right"'),
              ('in_right_coalition_prussia', 'prussia_gov == "Right"'),
              ('was_in_right_coalition_prussia', 'former_prussia_gov == "Right"'),

              # PopFront Coalitions
              ('was_in_popular_front_prussia = 1', 'former_prussia_gov = "Popular-Front"'),
              ('was_in_popular_front_prussia == 1', 'former_prussia_gov == "Popular-Front"'),
              ('in_popular_front_prussia = 1', 'prussia_gov = "Popular-Front"'),
              ('in_popular_front_prussia == 1', 'prussia_gov == "Popular-Front"'),
              ('was_in_popular_front_prussia', 'former_prussia_gov == "Popular-Front"'),
              ('in_popular_front_prussia', 'prussia_gov == "Popular-Front"'),

              # Left Coalitions
              ('was_in_left_front_prussia = 1', 'former_prussia_gov = "Left"'),
              ('was_in_left_front_prussia == 1', 'former_prussia_gov == "Left"'),
              ('in_left_front_prussia = 1', 'prussia_gov = "Left"'),
              ('in_left_front_prussia == 1', 'prussia_gov == "Left"'),
              ('was_in_left_front_prussia', 'former_prussia_gov == "Left"'),
              ('in_left_front_prussia', 'prussia_gov == "Left"'),

              # SPD Coalitions
              ('was_in_spd_majority_prussia = 1', 'former_prussia_gov = "SPD"'),
              ('was_in_spd_majority_prussia == 1', 'former_prussia_gov == "SPD"'),
              ('in_spd_majority_prussia = 1', 'prussia_gov = "SPD"'),
              ('in_spd_majority_prussia == 1', 'prussia_gov == "SPD"'),
              ('was_in_spd_majority_prussia', 'former_prussia_gov == "SPD"'),
              ('in_spd_majority_prussia', 'prussia_gov == "SPD"'),

              # NSDAP Coalitions
              ('was_in_far_right_coalition_prussia = 1', 'former_prussia_gov = "Far-Right"'),
              ('was_in_far_right_coalition_prussia == 1', 'former_prussia_gov == "Far-Right"'),
              ('in_far_right_coalition_prussia = 1', 'prussia_gov = "Far-Right"'),
              ('in_far_right_coalition_prussia == 1', 'prussia_gov == "Far-Right"'),
              ('was_in_far_right_coalition_prussia', 'former_prussia_gov == "Far-Right"'),
              ('in_far_right_coalition_prussia', 'prussia_gov == "Far-Right"'),


// .......

title: Presidential Election Candidates
subtitle: Should we field our own candidate?
new-page: true
tags: event
max-visits: 1






= Test Presidential Election Candidates

Text, text, text, whatever

- @dpp_offer_1925
- @kpd_maintains_agreement
- @kpd_says_fuck_you


@dpp_offer_1925
view-if: ddp_relation >= 25
title: The <span style="color: [+ ddp_colour +];">**DDP**</span> proposes a united WEIMAR candidate.
subtitle: They think we should focus the republican vote in one candidate from the start.

The <span style="color: [+ ddp_colour +];">**DDP**</span> proposes the independent politician Walter Simons as a candidate for the Weimar Coalition. They have previously tried to rally the bourgeois parties behind him which didn't get much attention from other parties.

- @wow_literally_soooo_cool
- @the_ddp_was_so_dumb_really


@wow_literally_soooo_cool
title: We will support Simon.
subtitle: The <span style="color: [+ z_colour +];">**Centrists**</span> prefer running their own candidate. This decision is unpopular within our party.
on-arrival: spd_support_simon


@the_ddp_was_so_dumb_really
title: We won't support Simon.


@kpd_maintains_agreement
title: The <span style="color: [+ kpd_colour +];">**KPD**</span> will support a candidate of the United Left
view-if: kpd_unity_support == 1 and kpd_relation >= 45


@kpd_says_fuck_you
title: The <span style="color: [+ kpd_colour +];">**KPD**</span> withdraws support for united action with us.
view-if: kpd_unity_support == 1 and kpd_relation < 45
on-arrival: kpd_unity_support = 0

Even though the <span style="color: [+ kpd_colour +];">**KPD**</span> has pledged support to a candidate uniting the worker's parties, our relations have suffered too much since the agreement was reached. Ernst Thälmann will run.


- @view_candidates_1: View the running candidates.

@view_candidates_1

- @reichsblock


@reichsblock