<script setup>
import Text from '~/components/elements/Text.vue'
import Section from '~/components/layout/Section.vue'

useHead({
    title: 'Confidentialité des outils privés - Guillaume Cazin',
    meta: [{ name: 'robots', content: 'noindex, nofollow' }],
})
</script>

<template>
    <Section
        title="Confidentialité des outils privés"
        title-selector="h1"
        class="pt-16 lg:pt-0"
    >
        <div class="space-y-4">
            <Text>
                Guillaume Cazin utilise un outil de gestion privé, hébergé sur
                dashboard.gcazin.com et réservé à son seul usage. Avec son
                accord donné sur la page de Google, cet outil se connecte à sa
                propre chaîne YouTube par les services API YouTube pour trois
                usages : mettre en ligne les vidéos qu'il a validées, lire le
                nom et l'identifiant de la chaîne, et lire les statistiques de
                ses vidéos.
            </Text>
            <Text>
                Aucune donnée d'un autre utilisateur de Google ou de YouTube
                n'est demandée. Les données reçues ne sont ni vendues, ni
                partagées, ni utilisées pour de la publicité ciblée.
                L'autorisation est conservée chiffrée et supprimée dès que la
                chaîne est déconnectée. Elle peut aussi être retirée à tout
                moment depuis les
                <a href="https://myaccount.google.com/connections"
                    >paramètres du compte Google</a
                >.
            </Text>
            <Text>
                L'usage de YouTube est soumis aux
                <a href="https://www.youtube.com/t/terms"
                    >conditions d'utilisation de YouTube</a
                >
                et aux
                <a href="https://policies.google.com/privacy"
                    >règles de confidentialité de Google</a
                >.
            </Text>
            <Text>
                Le même outil lit, avec le même accord, le nom de son compte
                TikTok et les chiffres publics de ses vidéos : vues, mentions
                j'aime, commentaires et partages. Il y dépose aussi les vidéos
                qu'il a validées, en brouillon : lui seul les publie.
                L'autorisation est conservée et supprimée de la même façon.
            </Text>
            <Text>Contact : contact@guillaume-cazin.fr.</Text>
        </div>
    </Section>
</template>
