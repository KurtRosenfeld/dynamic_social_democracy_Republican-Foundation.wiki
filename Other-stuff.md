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






if (Q.interior_minister_party == "SPD") Q.inmi_colour = Q.spd_colour; // I did nothing wrong
if (Q.interior_minister_party == "KPD") Q.inmi_colour = Q.kpd_colour;
if (Q.interior_minister_party == "SAPD") Q.inmi_colour = Q.sapd_colour;
if (Q.interior_minister_party == "SB") Q.inmi_colour = Q.sb_colour;
if (Q.interior_minister_party == "USPD") Q.inmi_colour = Q.uspd_colour;
if (Q.interior_minister_party == "ASPD") Q.inmi_colour = Q.aspd_colour;
if (Q.interior_minister_party == "DDP") Q.inmi_colour = Q.ddp_colour;
if (Q.interior_minister_party == "LVP") Q.inmi_colour = Q.lvp_colour;
if (Q.interior_minister_party == "Z") Q.inmi_colour = Q.z_colour;
if (Q.interior_minister_party == "BVP") Q.inmi_colour = Q.bvp_colour;
if (Q.interior_minister_party == "DVP") Q.inmi_colour = Q.dvp_colour;
if (Q.interior_minister_party == "DNVP") Q.inmi_colour = Q.dnvp_colour;
if (Q.interior_minister_party == "NSDAP") Q.inmi_colour = Q.nsdap_colour;
if (Q.interior_minister_party == "I") Q.inmi_colour = Q.i_colour;
if (Q.interior_minister_party == "DVFP") Q.inmi_colour = '#3D3D3D';
if (Q.interior_minister_party == dbp_name) Q.inmi_colour = '#38C538';
if (Q.interior_minister_party == "WP") Q.inmi_colour = '#b8996f';
if (Q.interior_minister_party == "CSVD") Q.inmi_colour = '#b8996f';
if (Q.interior_minister_party == "CNBL") Q.inmi_colour = '#b8996f';

if (Q.labor_minister_party == "SPD") Q.lami_colour = Q.spd_colour;
if (Q.labor_minister_party == "KPD") Q.lami_colour = Q.kpd_colour;
if (Q.labor_minister_party == "SAPD") Q.lami_colour = Q.sapd_colour;
if (Q.labor_minister_party == "SB") Q.lami_colour = Q.sb_colour;
if (Q.labor_minister_party == "USPD") Q.lami_colour = Q.uspd_colour;
if (Q.labor_minister_party == "ASPD") Q.lami_colour = Q.aspd_colour;
if (Q.labor_minister_party == "DDP") Q.lami_colour = Q.ddp_colour;
if (Q.labor_minister_party == "LVP") Q.lami_colour = Q.lvp_colour;
if (Q.labor_minister_party == "Z") Q.lami_colour = Q.z_colour;
if (Q.labor_minister_party == "BVP") Q.lami_colour = Q.bvp_colour;
if (Q.labor_minister_party == "DVP") Q.lami_colour = Q.dvp_colour;
if (Q.labor_minister_party == "DNVP") Q.lami_colour = Q.dnvp_colour;
if (Q.labor_minister_party == "NSDAP") Q.lami_colour = Q.nsdap_colour;
if (Q.labor_minister_party == "I") Q.lami_colour = Q.i_colour;
if (Q.labor_minister_party == "DVFP") Q.lami_colour = '#3D3D3D';
if (Q.labor_minister_party == dbp_name) Q.lami_colour = '#38C538';
if (Q.labor_minister_party == "WP") Q.lami_colour = '#b8996f';
if (Q.labor_minister_party == "CSVD") Q.lami_colour = '#b8996f';
if (Q.labor_minister_party == "CNBL") Q.lami_colour = '#b8996f';

if (Q.justice_minister_party == "SPD") Q.jumi_colour = Q.spd_colour;
if (Q.justice_minister_party == "KPD") Q.jumi_colour = Q.kpd_colour;
if (Q.justice_minister_party == "SAPD") Q.jumi_colour = Q.sapd_colour;
if (Q.justice_minister_party == "SB") Q.jumi_colour = Q.sb_colour;
if (Q.justice_minister_party == "USPD") Q.jumi_colour = Q.uspd_colour;
if (Q.justice_minister_party == "ASPD") Q.jumi_colour = Q.aspd_colour;
if (Q.justice_minister_party == "DDP") Q.jumi_colour = Q.ddp_colour;
if (Q.justice_minister_party == "LVP") Q.jumi_colour = Q.lvp_colour;
if (Q.justice_minister_party == "Z") Q.jumi_colour = Q.z_colour;
if (Q.justice_minister_party == "BVP") Q.jumi_colour = Q.bvp_colour;
if (Q.justice_minister_party == "DVP") Q.jumi_colour = Q.dvp_colour;
if (Q.justice_minister_party == "DNVP") Q.jumi_colour = Q.dnvp_colour;
if (Q.justice_minister_party == "NSDAP") Q.jumi_colour = Q.nsdap_colour;
if (Q.justice_minister_party == "I") Q.jumi_colour = Q.i_colour;
if (Q.justice_minister_party == "DVFP") Q.jumi_colour = '#3D3D3D';
if (Q.justice_minister_party == dbp_name) Q.jumi_colour = '#38C538';
if (Q.justice_minister_party == "WP") Q.jumi_colour = '#b8996f';
if (Q.justice_minister_party == "CSVD") Q.jumi_colour = '#b8996f';
if (Q.justice_minister_party == "CNBL") Q.jumi_colour = '#b8996f';

if (Q.foreign_minister_party == "SPD") Q.fomi_colour = Q.spd_colour;
if (Q.foreign_minister_party == "KPD") Q.fomi_colour = Q.kpd_colour;
if (Q.foreign_minister_party == "SAPD") Q.fomi_colour = Q.sapd_colour;
if (Q.foreign_minister_party == "SB") Q.fomi_colour = Q.sb_colour;
if (Q.foreign_minister_party == "USPD") Q.fomi_colour = Q.uspd_colour;
if (Q.foreign_minister_party == "ASPD") Q.fomi_colour = Q.aspd_colour;
if (Q.foreign_minister_party == "DDP") Q.fomi_colour = Q.ddp_colour;
if (Q.foreign_minister_party == "LVP") Q.fomi_colour = Q.lvp_colour;
if (Q.foreign_minister_party == "Z") Q.fomi_colour = Q.z_colour;
if (Q.foreign_minister_party == "BVP") Q.fomi_colour = Q.bvp_colour;
if (Q.foreign_minister_party == "DVP") Q.fomi_colour = Q.dvp_colour;
if (Q.foreign_minister_party == "DNVP") Q.fomi_colour = Q.dnvp_colour;
if (Q.foreign_minister_party == "NSDAP") Q.fomi_colour = Q.nsdap_colour;
if (Q.foreign_minister_party == "I") Q.fomi_colour = Q.i_colour;
if (Q.foreign_minister_party == "DVFP") Q.fomi_colour = '#3D3D3D';
if (Q.foreign_minister_party == dbp_name) Q.fomi_colour = '#38C538';
if (Q.foreign_minister_party == "WP") Q.fomi_colour = '#b8996f';
if (Q.foreign_minister_party == "CSVD") Q.fomi_colour = '#b8996f';
if (Q.foreign_minister_party == "CNBL") Q.fomi_colour = '#b8996f';

if (Q.finance_minister_party == "SPD") Q.fimi_colour = Q.spd_colour;
if (Q.finance_minister_party == "KPD") Q.fimi_colour = Q.kpd_colour;
if (Q.finance_minister_party == "SAPD") Q.fimi_colour = Q.sapd_colour;
if (Q.finance_minister_party == "SB") Q.fimi_colour = Q.sb_colour;
if (Q.finance_minister_party == "USPD") Q.fimi_colour = Q.uspd_colour;
if (Q.finance_minister_party == "ASPD") Q.fimi_colour = Q.aspd_colour;
if (Q.finance_minister_party == "DDP") Q.fimi_colour = Q.ddp_colour;
if (Q.finance_minister_party == "LVP") Q.fimi_colour = Q.lvp_colour;
if (Q.finance_minister_party == "Z") Q.fimi_colour = Q.z_colour;
if (Q.finance_minister_party == "BVP") Q.fimi_colour = Q.bvp_colour;
if (Q.finance_minister_party == "DVP") Q.fimi_colour = Q.dvp_colour;
if (Q.finance_minister_party == "DNVP") Q.fimi_colour = Q.dnvp_colour;
if (Q.finance_minister_party == "NSDAP") Q.fimi_colour = Q.nsdap_colour;
if (Q.finance_minister_party == "I") Q.fimi_colour = Q.i_colour;
if (Q.finance_minister_party == "DVFP") Q.fimi_colour = '#3D3D3D';
if (Q.finance_minister_party == dbp_name) Q.fimi_colour = '#38C538';
if (Q.finance_minister_party == "WP") Q.fimi_colour = '#b8996f';
if (Q.finance_minister_party == "CSVD") Q.fimi_colour = '#b8996f';
if (Q.finance_minister_party == "CNBL") Q.fimi_colour = '#b8996f';

if (Q.economic_minister_party == "SPD") Q.ecmi_colour = Q.spd_colour;
if (Q.economic_minister_party == "KPD") Q.ecmi_colour = Q.kpd_colour;
if (Q.economic_minister_party == "SAPD") Q.ecmi_colour = Q.sapd_colour;
if (Q.economic_minister_party == "SB") Q.ecmi_colour = Q.sb_colour;
if (Q.economic_minister_party == "USPD") Q.ecmi_colour = Q.uspd_colour;
if (Q.economic_minister_party == "ASPD") Q.ecmi_colour = Q.aspd_colour;
if (Q.economic_minister_party == "DDP") Q.ecmi_colour = Q.ddp_colour;
if (Q.economic_minister_party == "LVP") Q.ecmi_colour = Q.lvp_colour;
if (Q.economic_minister_party == "Z") Q.ecmi_colour = Q.z_colour;
if (Q.economic_minister_party == "BVP") Q.ecmi_colour = Q.bvp_colour;
if (Q.economic_minister_party == "DVP") Q.ecmi_colour = Q.dvp_colour;
if (Q.economic_minister_party == "DNVP") Q.ecmi_colour = Q.dnvp_colour;
if (Q.economic_minister_party == "NSDAP") Q.ecmi_colour = Q.nsdap_colour;
if (Q.economic_minister_party == "I") Q.ecmi_colour = Q.i_colour;
if (Q.economic_minister_party == "DVFP") Q.ecmi_colour = '#3D3D3D';
if (Q.economic_minister_party == dbp_name) Q.ecmi_colour = '#38C538';
if (Q.economic_minister_party == "WP") Q.ecmi_colour = '#b8996f';
if (Q.economic_minister_party == "CSVD") Q.ecmi_colour = '#b8996f';
if (Q.economic_minister_party == "CNBL") Q.ecmi_colour = '#b8996f';

if (Q.agriculture_minister_party == "SPD") Q.agmi_colour = Q.spd_colour;
if (Q.agriculture_minister_party == "KPD") Q.agmi_colour = Q.kpd_colour;
if (Q.agriculture_minister_party == "SAPD") Q.agmi_colour = Q.sapd_colour;
if (Q.agriculture_minister_party == "SB") Q.agmi_colour = Q.sb_colour;
if (Q.agriculture_minister_party == "USPD") Q.agmi_colour = Q.uspd_colour;
if (Q.agriculture_minister_party == "ASPD") Q.agmi_colour = Q.aspd_colour;
if (Q.agriculture_minister_party == "DDP") Q.agmi_colour = Q.ddp_colour;
if (Q.agriculture_minister_party == "LVP") Q.agmi_colour = Q.lvp_colour;
if (Q.agriculture_minister_party == "Z") Q.agmi_colour = Q.z_colour;
if (Q.agriculture_minister_party == "BVP") Q.agmi_colour = Q.bvp_colour;
if (Q.agriculture_minister_party == "DVP") Q.agmi_colour = Q.dvp_colour;
if (Q.agriculture_minister_party == "DNVP") Q.agmi_colour = Q.dnvp_colour;
if (Q.agriculture_minister_party == "NSDAP") Q.agmi_colour = Q.nsdap_colour;
if (Q.agriculture_minister_party == "I") Q.agmi_colour = Q.i_colour;
if (Q.agriculture_minister_party == "DVFP") Q.agmi_colour = '#3D3D3D';
if (Q.agriculture_minister_party == dbp_name) Q.agmi_colour = '#38C538';
if (Q.agriculture_minister_party == "WP") Q.agmi_colour = '#b8996f';
if (Q.agriculture_minister_party == "CSVD") Q.agmi_colour = '#b8996f';
if (Q.agriculture_minister_party == "CNBL") Q.agmi_colour = '#b8996f';

if (Q.reichswehr_minister_party == "SPD") Q.remi_colour = Q.spd_colour;
if (Q.reichswehr_minister_party == "KPD") Q.remi_colour = Q.kpd_colour;
if (Q.reichswehr_minister_party == "SAPD") Q.remi_colour = Q.sapd_colour;
if (Q.reichswehr_minister_party == "SB") Q.remi_colour = Q.sb_colour;
if (Q.reichswehr_minister_party == "USPD") Q.remi_colour = Q.uspd_colour;
if (Q.reichswehr_minister_party == "ASPD") Q.remi_colour = Q.aspd_colour;
if (Q.reichswehr_minister_party == "DDP") Q.remi_colour = Q.ddp_colour;
if (Q.reichswehr_minister_party == "LVP") Q.remi_colour = Q.lvp_colour;
if (Q.reichswehr_minister_party == "Z") Q.remi_colour = Q.z_colour;
if (Q.reichswehr_minister_party == "BVP") Q.remi_colour = Q.bvp_colour;
if (Q.reichswehr_minister_party == "DVP") Q.remi_colour = Q.dvp_colour;
if (Q.reichswehr_minister_party == "DNVP") Q.remi_colour = Q.dnvp_colour;
if (Q.reichswehr_minister_party == "NSDAP") Q.remi_colour = Q.nsdap_colour;
if (Q.reichswehr_minister_party == "I") Q.remi_colour = Q.i_colour;
if (Q.reichswehr_minister_party == "DVFP") Q.remi_colour = '#3D3D3D';
if (Q.reichswehr_minister_party == dbp_name) Q.remi_colour = '#38C538';
if (Q.reichswehr_minister_party == "WP") Q.remi_colour = '#b8996f';
if (Q.reichswehr_minister_party == "CSVD") Q.remi_colour = '#b8996f';
if (Q.reichswehr_minister_party == "CNBL") Q.remi_colour = '#b8996f';

if (Q.postal_minister_party == "SPD") Q.pomi_colour = Q.spd_colour;
if (Q.postal_minister_party == "KPD") Q.pomi_colour = Q.kpd_colour;
if (Q.postal_minister_party == "SAPD") Q.pomi_colour = Q.sapd_colour;
if (Q.postal_minister_party == "SB") Q.pomi_colour = Q.sb_colour;
if (Q.postal_minister_party == "USPD") Q.pomi_colour = Q.uspd_colour;
if (Q.postal_minister_party == "ASPD") Q.pomi_colour = Q.aspd_colour;
if (Q.postal_minister_party == "DDP") Q.pomi_colour = Q.ddp_colour;
if (Q.postal_minister_party == "LVP") Q.pomi_colour = Q.lvp_colour;
if (Q.postal_minister_party == "Z") Q.pomi_colour = Q.z_colour;
if (Q.postal_minister_party == "BVP") Q.pomi_colour = Q.bvp_colour;
if (Q.postal_minister_party == "DVP") Q.pomi_colour = Q.dvp_colour;
if (Q.postal_minister_party == "DNVP") Q.pomi_colour = Q.dnvp_colour;
if (Q.postal_minister_party == "NSDAP") Q.pomi_colour = Q.nsdap_colour;
if (Q.postal_minister_party == "I") Q.pomi_colour = Q.i_colour;
if (Q.postal_minister_party == "DVFP") Q.pomi_colour = '#3D3D3D';
if (Q.postal_minister_party == dbp_name) Q.pomi_colour = '#38C538';
if (Q.postal_minister_party == "WP") Q.pomi_colour = '#b8996f';
if (Q.postal_minister_party == "CSVD") Q.pomi_colour = '#b8996f';
if (Q.postal_minister_party == "CNBL") Q.pomi_colour = '#b8996f';

if (Q.transport_minister_party == "SPD") Q.trmi_colour = Q.spd_colour;
if (Q.transport_minister_party == "KPD") Q.trmi_colour = Q.kpd_colour;
if (Q.transport_minister_party == "SAPD") Q.trmi_colour = Q.sapd_colour;
if (Q.transport_minister_party == "SB") Q.trmi_colour = Q.sb_colour;
if (Q.transport_minister_party == "USPD") Q.trmi_colour = Q.uspd_colour;
if (Q.transport_minister_party == "ASPD") Q.trmi_colour = Q.aspd_colour;
if (Q.transport_minister_party == "DDP") Q.trmi_colour = Q.ddp_colour;
if (Q.transport_minister_party == "LVP") Q.trmi_colour = Q.lvp_colour;
if (Q.transport_minister_party == "Z") Q.trmi_colour = Q.z_colour;
if (Q.transport_minister_party == "BVP") Q.trmi_colour = Q.bvp_colour;
if (Q.transport_minister_party == "DVP") Q.trmi_colour = Q.dvp_colour;
if (Q.transport_minister_party == "DNVP") Q.trmi_colour = Q.dnvp_colour;
if (Q.transport_minister_party == "NSDAP") Q.trmi_colour = Q.nsdap_colour;
if (Q.transport_minister_party == "I") Q.trmi_colour = Q.i_colour;
if (Q.transport_minister_party == "DVFP") Q.trmi_colour = '#3D3D3D';
if (Q.transport_minister_party == dbp_name) Q.trmi_colour = '#38C538';
if (Q.transport_minister_party == "WP") Q.trmi_colour = '#b8996f';
if (Q.transport_minister_party == "CSVD") Q.trmi_colour = '#b8996f';
if (Q.transport_minister_party == "CNBL") Q.trmi_colour = '#b8996f';