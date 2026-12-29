flowchart TD
    %% Styling Definitions
    classDef uk fill:#eef6ff,stroke:#2b6cb0,stroke-width:2px,color:#1a202c
    classDef pre1915 fill:#f7fafc,stroke:#4a5568,stroke-width:2px,color:#1a202c
    classDef us1915 fill:#ebf8ff,stroke:#3182ce,stroke-width:2px,color:#1a202c
    classDef us1918 fill:#f0fff4,stroke:#2f855a,stroke-width:2px,color:#1a202c
    classDef post1920 fill:#fefcbf,stroke:#b7791f,stroke-width:2px,color:#1a202c
    classDef congress fill:#fff5f5,stroke:#c53030,stroke-width:2px,color:#1a202c

    %% STAGE 1: PRE-1915 FOUNDATIONS & BRITISH BLUEPRINT
    subgraph S1 ["1. Pre-1915 Institutional Base & British Blueprint (1828–1915)"]
        APS["<b>American Peace Society (1828 / 1911)</b><br/><i>Colorado Bldg, Washington, D.C.</i><br/>Burton, Taft, Carnegie, Bryan, Dutton,<br/>Gulick, Kirchwey, Moore, Woolley, Addams"]:::pre1915
        CEIP["<b>Carnegie Endowment (1910)</b><br/>Elihu Root, James Brown Scott,<br/>Andrew Carnegie"]:::pre1915
        BRYCE["<b>British Bryce Group (Nov. 1914)</b><br/>Viscount Bryce, G. L. Dickinson, Graham Wallas,<br/>J. A. Hobson, Willoughby Dickinson, Ponsonby"]:::uk
        LNS["<b>London League of Nations Society (May 1915)</b><br/>Willoughby Dickinson, Lord Courtney,<br/>Lord Parmoor, Margery Spring Rice"]:::uk
    end

    %% STAGE 2: WARTIME SPLIT & AMERICAN MOBILIZATION
    subgraph S2 ["2. Wartime Split & Dual U.S. Mobilization (1915–1918)"]
        LEP["<b>League to Enforce Peace (June 1915)</b><br/><i>Establishment / Sanctions Wing</i><br/>Taft, A. L. Lowell, Theodore Marburg,<br/>William H. Short, Hamilton Holt, E. A. Filene"]:::us1915
        INQ["<b>Col. House's 'The Inquiry' (1917–1918)</b><br/><i>Secret Paris Peace Brain Trust</i><br/>Walter Lippmann, C. H. Haskins, D. H. Miller,<br/>G. H. Blakeslee, Allyn Young, A. A. Berle Jr."]:::us1915
        LFNA18["<b>League of Free Nations Assoc. (Nov. 30, 1918)</b><br/><i>The Survey 95-Signer Progressive/Labor Wing</i><br/>Paul Kellogg, Frankfurter, Croly, Straight, Dewey,<br/>Beard, Schiff, Hillman, Dutton, Gulick, White, Forbes"]:::us1918
        LNU["<b>British League of Nations Union (Oct. 1918)</b><br/>Merged Bryce Group + League of Nations Society<br/>+ British League of Free Nations Assoc."]:::uk
    end

    %% STAGE 3: PARIS & POST-VERSAILLES CONSOLIDATION
    subgraph S3 ["3. Paris Peace Conference & Post-Versailles Pivot (1919–1921)"]
        MAJ["<b>Hotel Majestic Agreement (May 30, 1919)</b><br/>Anglo-American Paris delegates plan permanent<br/>joint foreign-policy institutes"]:::post1920
        LFNA20["<b>LFNA Post-Senate-Defeat Luncheon (Mar. 30, 1920)</b><br/><i>40-Person Wall St. / Inquiry / Reform Pivot</i><br/>Warburg, Cravath, Hoover, Cotton, Hand,<br/>Mack, Lippmann, Haskins, Miller, Moore, Woolley"]:::us1918
        CFR18["<b>Original CFR Dinner Club (June 1918)</b><br/>Elihu Root, Paul D. Cravath,<br/>108 Wall Street lawyers & bankers"]:::post1920
    end

    %% STAGE 4: PERMANENT INSTITUTIONAL OUTCOMES & CONGRESS
    subgraph S4 ["4. Permanent 1920–1921 Institutions & U.S. Congressional Counterparts"]
        CHATHAM["<b>Chatham House / RIIA (1920)</b><br/>London British Institute of<br/>International Affairs"]:::uk
        CFR21["<b>Council on Foreign Relations (July 1921)</b><br/>Merged The Inquiry + 1918 CFR Club;<br/>launched <i>Foreign Affairs</i> (1922)"]:::post1920
        FPA21["<b>Foreign Policy Association (1921)</b><br/>Renamed from LFNA; led by<br/>James G. McDonald & Paul Kellogg"]:::post1920
        SENATE["<b>U.S. Senate Foreign Relations Committee</b><br/><i>Constitutional Treaty Veto (2/3 Vote)</i><br/>Henry Cabot Lodge, Borah, Hitchcock, Elihu Root"]:::congress
        HOUSE["<b>U.S. House Foreign Affairs Committee</b><br/><i>Appropriations, Tariffs & Foreign Service</i><br/>Henry D. Flood, Stephen G. Porter, T. E. Burton"]:::congress
    end

    %% CONNECTIONS & CROSSOVERS
    CEIP --> APS
    APS -- "1915 Sanctions Split:<br/>Taft, Marburg, Short" --> LEP
    APS -- "8 Direct Crossovers:<br/>Dutton, Gulick, White, Forbes,<br/>Kirchwey, Addams, Moore, Woolley" --> LFNA18
    BRYCE -- "Feb. 1915 Proposals<br/>via Taft & Filene" --> LEP
    BRYCE --> LNS
    LNS --> LNU
    BRYCE -. "Wallas & Gleason<br/>Transatlantic Bridge" .-> LFNA18
    LEP --> LFNA18
    INQ --> MAJ
    LNU --> MAJ
    INQ -- "6 Alumni Join" --> LFNA20
    LFNA18 --> LFNA20
    MAJ --> CHATHAM
    MAJ --> CFR21
    CFR18 --> CFR21
    LFNA20 --> FPA21
    LFNA20 -- "Warburg, Cravath,<br/>Inquiry Alumni" --> CFR21

    %% CONGRESSIONAL INTERACTIONS
    SENATE -. "Lodge & Irreconcilables<br/>Block Versailles (1919–1920)" .-> LFNA20
    CFR21 -. "Extra-Constitutional<br/>Policy Apparatus" .-> SENATE
    FPA21 -. "Public Lobbying &<br/>Congressional Briefings" .-> SENATE
    APS -- "Burton, Bartholdt,<br/>Slayden" --> HOUSE
    CFR21 -. "Rogers Act (1924)<br/>Foreign Service Reform" .-> HOUSE
