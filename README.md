# .github/workflows/daily-learning.yml
name: Daily Learning Update

on:
  schedule:
    - cron: '0 8 * * *' # Tous les jours à 8h UTC
  workflow_dispatch: # Permet de déclencher manuellement

jobs:
  update-learning:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          
      - name: Generate daily entry
        run: |
          # Créer le dossier s'il n'existe pas
          mkdir -p daily-notes
          
          # Générer la date
          DATE=$(date +"%Y-%m-%d")
          YEAR=$(date +"%Y")
          MONTH=$(date +"%m")
          
          # Créer la structure de dossiers
          mkdir -p "daily-notes/$YEAR/$MONTH"
          
          # Créer le fichier du jour s'il n'existe pas
          FILE="daily-notes/$YEAR/$MONTH/$DATE.md"
          
          if [ ! -f "$FILE" ]; then
            cat > "$FILE" << EOF
          # Apprentissage du $DATE
          
          ## 🎯 Objectifs du jour
          - [ ] Réviser les concepts vus hier
          - [ ] Apprendre quelque chose de nouveau
          - [ ] Pratiquer le code
          
          ## 📚 Ce que j'ai appris
          
          ## 💡 Insights
          
          ## 🔗 Ressources utiles
          
          ## 📝 Notes
          
          ---
          *Généré automatiquement le $DATE*
          EOF
          fi
          
          # Mettre à jour le README principal
          cat > README.md << EOF
          # 📚 Mon Journal d'Apprentissage
          
          Bienvenue dans mon journal d'apprentissage quotidien ! 
          
          ## 📊 Statistiques
          - 🗓️ Dernière mise à jour: $DATE
          - 📈 Jours d'activité: $(find daily-notes -name "*.md" | wc -l)
          - 🎯 Streak actuel: En cours...
          
          ## 📁 Structure
          - \`daily-notes/\` - Notes quotidiennes organisées par année/mois
          - \`projects/\` - Projets d'apprentissage
          - \`resources/\` - Ressources et liens utiles
          
          ## 🚀 Dernières activités
          $(ls -t daily-notes/*/* | head -5 | while read file; do echo "- [$(basename "$file" .md)]($file)"; done)
          
          ---
          *Mis à jour automatiquement chaque jour*
          EOF
          
      - name: Commit changes
        run: |
          git config --local user.email "action@github.com"
          git config --local user.name "Learning Bot"
          git add .
          
          # Vérifier s'il y a des changements
          if git diff --staged --quiet; then
            echo "Aucun changement à committer"
          else
            git commit -m "📚 Daily learning update - $(date +"%Y-%m-%d")"
            git push
          fi
