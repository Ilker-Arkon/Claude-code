# Claude-code
testen von claude anwendung
import React, { useState, useCallback, useRef } from 'react';
import { Plus, Trash2, Type, Layout, Palette, Move, Copy, Eye, Download, Undo, Redo, Grid, Layers, Box, AlignLeft, AlignCenter, AlignRight, Bold, Italic, Image, Star, Users, Award, Phone, Mail, MapPin, Clock, ChevronRight, ChevronDown, Zap, Shield, Heart, Target, Briefcase, Menu, X, Settings, Code, MousePointer, Upload, FolderOpen, Sparkles, Building2, Utensils, Wrench, Scissors, ShoppingBag, Dumbbell, Camera, Car, Home, Laptop, Coffee } from 'lucide-react';

// ============================================
// KONFIGURATION
// ============================================

const fontOptions = [
  { name: 'Poppins', value: "'Poppins', sans-serif" },
  { name: 'Playfair Display', value: "'Playfair Display', serif" },
  { name: 'Roboto Slab', value: "'Roboto Slab', serif" },
  { name: 'Montserrat', value: "'Montserrat', sans-serif" },
  { name: 'Open Sans', value: "'Open Sans', sans-serif" },
  { name: 'Lato', value: "'Lato', sans-serif" },
  { name: 'Merriweather', value: "'Merriweather', serif" },
  { name: 'Cormorant Garamond', value: "'Cormorant Garamond', serif" },
  { name: 'Oswald', value: "'Oswald', sans-serif" },
  { name: 'Raleway', value: "'Raleway', sans-serif" },
];

const colorSchemes = [
  { name: 'Elegant Dunkel', primary: '#c9a962', secondary: '#1a1a1a', background: '#0d0d0d', text: '#ffffff', accent: '#8b7355' },
  { name: 'Modern Blau', primary: '#3b82f6', secondary: '#1e40af', background: '#ffffff', text: '#1f2937', accent: '#60a5fa' },
  { name: 'Natur Grün', primary: '#22c55e', secondary: '#166534', background: '#f0fdf4', text: '#14532d', accent: '#86efac' },
  { name: 'Luxus Gold', primary: '#d4af37', secondary: '#2d2d2d', background: '#1a1a1a', text: '#f5f5f5', accent: '#ffd700' },
  { name: 'Minimalist', primary: '#000000', secondary: '#333333', background: '#ffffff', text: '#111111', accent: '#666666' },
  { name: 'Warm Orange', primary: '#f97316', secondary: '#c2410c', background: '#fffbeb', text: '#7c2d12', accent: '#fdba74' },
  { name: 'Elegant Lila', primary: '#8b5cf6', secondary: '#6d28d9', background: '#faf5ff', text: '#4c1d95', accent: '#c4b5fd' },
  { name: 'Corporate Blau', primary: '#0ea5e9', secondary: '#0369a1', background: '#f8fafc', text: '#0f172a', accent: '#38bdf8' },
];

const containerLayouts = [
  { id: 'single', name: 'Einzeln', columns: 1, icon: '▣', widths: ['100%'] },
  { id: 'two-equal', name: '2 Gleich', columns: 2, widths: ['50%', '50%'], icon: '▥' },
  { id: 'two-left', name: '2 Links', columns: 2, widths: ['66%', '34%'], icon: '▤' },
  { id: 'two-right', name: '2 Rechts', columns: 2, widths: ['34%', '66%'], icon: '▦' },
  { id: 'three-equal', name: '3 Gleich', columns: 3, widths: ['33.33%', '33.33%', '33.33%'], icon: '▦▦' },
  { id: 'four-equal', name: '4 Gleich', columns: 4, widths: ['25%', '25%', '25%', '25%'], icon: '▦▦▦' },
];

const widgetTypes = [
  { id: 'heading', name: 'Überschrift', icon: Type, defaultContent: 'Überschrift' },
  { id: 'text', name: 'Text', icon: AlignLeft, defaultContent: 'Hier steht Ihr Text. Klicken Sie zum Bearbeiten.' },
  { id: 'button', name: 'Button', icon: Box, defaultContent: 'Klicken' },
  { id: 'image', name: 'Bild', icon: Image, defaultContent: 'https://images.unsplash.com/photo-1497366216548-37526070297c?w=800' },
  { id: 'spacer', name: 'Abstand', icon: Move, defaultContent: '' },
  { id: 'divider', name: 'Trennlinie', icon: Grid, defaultContent: '' },
  { id: 'list', name: 'Liste', icon: AlignLeft, defaultContent: 'Punkt 1\nPunkt 2\nPunkt 3' },
];

const iconMap = {
  target: Target, zap: Zap, shield: Shield, heart: Heart, award: Award,
  users: Users, clock: Clock, star: Star, briefcase: Briefcase, menu: Menu,
  phone: Phone, mail: Mail, mappin: MapPin
};

// ============================================
// FERTIGE THEMES / WEBSITE-VORLAGEN
// ============================================
const websiteThemes = [
  {
    id: 'theme-autosattlerei',
    name: 'Autosattlerei Lobig',
    category: 'Handwerk',
    icon: Car,
    description: 'Elegantes Design für Handwerksbetriebe mit dunklem Theme und goldenen Akzenten',
    preview: 'https://images.unsplash.com/photo-1489824904134-891ab64532f1?w=600',
    colors: { primary: '#c9a962', secondary: '#1a1a1a', background: '#0d0d0d', text: '#ffffff', accent: '#8b7355' },
    fonts: { heading: "'Playfair Display', serif", body: "'Poppins', sans-serif" },
    sections: [
      {
        sectionType: 'template',
        template: {
          type: 'header',
          style: 'classic',
          logo: { text: 'AUTOSATTLEREI LOBIG', hasImage: false },
          menuItems: ['Über uns', 'Leistungen', 'Galerie', 'Kontakt', 'Impressum']
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'hero',
          style: 'classic',
          backgroundImage: 'https://images.unsplash.com/photo-1489824904134-891ab64532f1?w=1600',
          overlay: 'rgba(0,0,0,0.7)',
          height: '85vh',
          content: { title: 'HANDWERK. KUNST. AUTOMOBIL.', subtitle: 'Ihre Spezialisten für individuelle Fahrzeuginnenausstattung', buttonText: 'JETZT ANFRAGEN', buttonStyle: 'outline' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'services',
          style: 'cards',
          title: 'UNSERE LEISTUNGEN',
          items: [
            { image: 'https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=400', title: 'Autositze - Leder & Klassik', description: 'Premium Materialien', link: 'Details ansehen' },
            { image: 'https://images.unsplash.com/photo-1542282088-72c9c27ed0cd?w=400', title: 'Lenkräder & Armaturen', description: 'Maßarbeit', link: 'Details ansehen' },
            { image: 'https://images.unsplash.com/photo-1552519507-da3b142c6e3d?w=400', title: 'Edle Materialien', description: 'Höchste Qualität', link: 'Details ansehen' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'features',
          style: 'why-us',
          title: 'WARUM LOBIG?',
          items: [
            { icon: 'award', title: 'Qualität', description: 'Höchste Ansprüche' },
            { icon: 'users', title: 'Erfahrung', description: 'Über 30 Jahre' },
            { icon: 'shield', title: 'Garantie', description: 'Auf alle Arbeiten' },
            { icon: 'clock', title: 'Pünktlich', description: 'Termintreu' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'about',
          style: 'classic',
          image: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?w=600',
          title: 'SEIT ÜBER 30 JAHREN ERFAHRUNG',
          subtitle: 'Meisterbetrieb für Fahrzeuginnenausstattung',
          text: 'Als familiengeführter Meisterbetrieb verbinden wir traditionelles Handwerk mit modernster Technik. Jedes Projekt ist für uns eine Herzensangelegenheit.',
          signature: 'Manfred Lobig, Gründer & Inhaber'
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'contact',
          style: 'full',
          title: 'KONTAKTIEREN SIE UNS',
          subtitle: 'Wir beraten Sie gerne persönlich',
          info: { address: 'Werkstattstraße 15, 80331 München', phone: '+49 89 123456', email: 'info@autosattlerei-lobig.de', hours: 'Mo-Fr: 8:00 - 18:00 Uhr' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'footer',
          style: 'full',
          logo: 'AUTOSATTLEREI LOBIG',
          description: 'Ihr Meisterbetrieb für Fahrzeuginnenausstattung seit 1990.',
          links: [
            { title: 'Navigation', items: ['Startseite', 'Leistungen', 'Galerie', 'Kontakt'] },
            { title: 'Rechtliches', items: ['Impressum', 'Datenschutz', 'AGB'] }
          ],
          copyright: '© 2024 Autosattlerei Lobig. Alle Rechte vorbehalten.'
        }
      }
    ]
  },
  {
    id: 'theme-restaurant',
    name: 'Bella Italia',
    category: 'Restaurant',
    icon: Utensils,
    description: 'Warmes, einladendes Design für Restaurants und Cafés',
    preview: 'https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=600',
    colors: { primary: '#dc2626', secondary: '#1c1917', background: '#fef2f2', text: '#1c1917', accent: '#fca5a5' },
    fonts: { heading: "'Playfair Display', serif", body: "'Lato', sans-serif" },
    sections: [
      {
        sectionType: 'template',
        template: {
          type: 'header',
          style: 'centered',
          logo: { text: 'BELLA ITALIA', hasImage: false },
          menuItems: ['Startseite', 'Speisekarte', 'Über uns', 'Reservierung', 'Kontakt']
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'hero',
          style: 'classic',
          backgroundImage: 'https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1600',
          overlay: 'rgba(0,0,0,0.5)',
          height: '80vh',
          content: { title: 'Willkommen bei Bella Italia', subtitle: 'Authentische italienische Küche im Herzen der Stadt', buttonText: 'Tisch reservieren', buttonStyle: 'filled' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'services',
          style: 'cards',
          title: 'Unsere Spezialitäten',
          items: [
            { image: 'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=400', title: 'Frische Pasta', description: 'Täglich hausgemacht', link: 'Zur Karte' },
            { image: 'https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=400', title: 'Pizza aus dem Holzofen', description: 'Original neapolitanisch', link: 'Zur Karte' },
            { image: 'https://images.unsplash.com/photo-1551024506-0bccd828d307?w=400', title: 'Dolci & Desserts', description: 'Süße Verführung', link: 'Zur Karte' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'testimonials',
          style: 'cards',
          title: 'Das sagen unsere Gäste',
          items: [
            { text: 'Das beste italienische Essen außerhalb Italiens! Die Pasta ist ein Traum.', author: 'Maria H.', company: 'Stammgast', rating: 5 },
            { text: 'Familiäre Atmosphäre und erstklassiger Service. Wir kommen immer wieder!', author: 'Familie Weber', company: 'Seit 2019', rating: 5 },
            { text: 'Die Pizza hier ist authentisch und unglaublich lecker. Absolute Empfehlung!', author: 'Luca M.', company: 'Feinschmecker', rating: 5 }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'cta',
          style: 'banner',
          title: 'Reservieren Sie Ihren Tisch',
          subtitle: 'Für besondere Anlässe oder gemütliche Abende - wir freuen uns auf Sie!',
          buttonText: 'Jetzt reservieren',
          backgroundStyle: 'gradient'
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'contact',
          style: 'simple',
          title: 'Besuchen Sie uns',
          info: { phone: '+49 123 456789', email: 'ciao@bella-italia.de' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'footer',
          style: 'simple',
          logo: 'BELLA ITALIA',
          copyright: '© 2024 Bella Italia. Alle Rechte vorbehalten.',
          links: ['Impressum', 'Datenschutz']
        }
      }
    ]
  },
  {
    id: 'theme-agency',
    name: 'Kreativ Agentur',
    category: 'Agentur',
    icon: Laptop,
    description: 'Modernes, minimalistisches Design für Agenturen und Startups',
    preview: 'https://images.unsplash.com/photo-1497366216548-37526070297c?w=600',
    colors: { primary: '#6366f1', secondary: '#1e1b4b', background: '#ffffff', text: '#1e1b4b', accent: '#a5b4fc' },
    fonts: { heading: "'Montserrat', sans-serif", body: "'Open Sans', sans-serif" },
    sections: [
      {
        sectionType: 'template',
        template: {
          type: 'header',
          style: 'classic',
          logo: { text: 'KREATIV.', hasImage: false },
          menuItems: ['Work', 'Services', 'About', 'Team', 'Contact']
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'hero',
          style: 'split',
          backgroundImage: 'https://images.unsplash.com/photo-1497366216548-37526070297c?w=800',
          content: { title: 'Wir gestalten digitale Erlebnisse', subtitle: 'Kreative Lösungen für Marken, die auffallen wollen. Von der Strategie bis zur Umsetzung - alles aus einer Hand.', buttonText: 'Projekt starten', buttonStyle: 'filled' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'features',
          style: 'stats',
          title: 'Unser Track Record',
          items: [
            { number: '150+', label: 'Projekte' },
            { number: '50+', label: 'Kunden' },
            { number: '12', label: 'Jahre Erfahrung' },
            { number: '8', label: 'Awards' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'services',
          style: 'icons',
          title: 'Unsere Services',
          items: [
            { icon: 'target', title: 'Strategie', description: 'Markenpositionierung & Konzeption' },
            { icon: 'zap', title: 'Design', description: 'UI/UX & Branding' },
            { icon: 'shield', title: 'Development', description: 'Web & App Entwicklung' },
            { icon: 'heart', title: 'Marketing', description: 'Digital Marketing & SEO' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'gallery',
          style: 'grid',
          title: 'Ausgewählte Arbeiten',
          images: [
            'https://images.unsplash.com/photo-1561070791-2526d30994b5?w=400',
            'https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=400',
            'https://images.unsplash.com/photo-1572044162444-ad60f128bdea?w=400',
            'https://images.unsplash.com/photo-1547658719-da2b51169166?w=400',
            'https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=400',
            'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=400'
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'about',
          style: 'team',
          title: 'Das Team',
          members: [
            { image: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?w=300', name: 'Max Fischer', role: 'Creative Director' },
            { image: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=300', name: 'Lisa Schmidt', role: 'Lead Designer' },
            { image: 'https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=300', name: 'Tom Weber', role: 'Tech Lead' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'cta',
          style: 'banner',
          title: 'Haben Sie ein Projekt?',
          subtitle: 'Lassen Sie uns gemeinsam etwas Großartiges erschaffen.',
          buttonText: 'Kontakt aufnehmen',
          backgroundStyle: 'gradient'
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'footer',
          style: 'full',
          logo: 'KREATIV.',
          description: 'Digitale Agentur für Marken mit Anspruch.',
          links: [
            { title: 'Services', items: ['Strategie', 'Design', 'Development', 'Marketing'] },
            { title: 'Legal', items: ['Impressum', 'Datenschutz'] }
          ],
          copyright: '© 2024 Kreativ Agentur. Made with ❤️ in Berlin.'
        }
      }
    ]
  },
  {
    id: 'theme-fitness',
    name: 'FitLife Studio',
    category: 'Fitness',
    icon: Dumbbell,
    description: 'Energiegeladenes Design für Fitnessstudios und Personal Trainer',
    preview: 'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=600',
    colors: { primary: '#f97316', secondary: '#1c1917', background: '#18181b', text: '#ffffff', accent: '#fdba74' },
    fonts: { heading: "'Oswald', sans-serif", body: "'Lato', sans-serif" },
    sections: [
      {
        sectionType: 'template',
        template: {
          type: 'header',
          style: 'classic',
          logo: { text: 'FITLIFE', hasImage: false },
          menuItems: ['Home', 'Kurse', 'Trainer', 'Preise', 'Kontakt']
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'hero',
          style: 'modern',
          backgroundImage: 'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=1600',
          overlay: 'linear-gradient(to right, rgba(0,0,0,0.9) 0%, rgba(0,0,0,0.4) 100%)',
          height: '90vh',
          content: { title: 'PUSH YOUR LIMITS', subtitle: 'Erreiche deine Fitnessziele mit professioneller Betreuung', buttonText: 'PROBETRAINING BUCHEN', buttonStyle: 'gradient' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'features',
          style: 'stats',
          title: 'FITLIFE IN ZAHLEN',
          items: [
            { number: '2000+', label: 'Mitglieder' },
            { number: '50+', label: 'Kurse pro Woche' },
            { number: '15', label: 'Personal Trainer' },
            { number: '24/7', label: 'Geöffnet' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'services',
          style: 'cards',
          title: 'UNSERE KURSE',
          items: [
            { image: 'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=400', title: 'HIIT Training', description: 'Intensives Intervalltraining', link: 'Mehr erfahren' },
            { image: 'https://images.unsplash.com/photo-1518611012118-696072aa579a?w=400', title: 'Yoga & Pilates', description: 'Balance für Körper & Geist', link: 'Mehr erfahren' },
            { image: 'https://images.unsplash.com/photo-1581009146145-b5ef050c149a?w=400', title: 'Krafttraining', description: 'Muskelaufbau & Definition', link: 'Mehr erfahren' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'cta',
          style: 'banner',
          title: 'STARTE JETZT DEINE TRANSFORMATION',
          subtitle: 'Kostenloses Probetraining für alle Neukunden',
          buttonText: 'JETZT STARTEN',
          backgroundStyle: 'gradient'
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'contact',
          style: 'simple',
          title: 'KONTAKT',
          info: { phone: '+49 123 456789', email: 'info@fitlife-studio.de' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'footer',
          style: 'simple',
          logo: 'FITLIFE',
          copyright: '© 2024 FitLife Studio. Alle Rechte vorbehalten.',
          links: ['Impressum', 'Datenschutz', 'AGB']
        }
      }
    ]
  },
  {
    id: 'theme-salon',
    name: 'Salon Elegance',
    category: 'Beauty',
    icon: Scissors,
    description: 'Stilvolles Design für Friseursalons und Beauty-Studios',
    preview: 'https://images.unsplash.com/photo-1560066984-138dadb4c035?w=600',
    colors: { primary: '#be185d', secondary: '#1f2937', background: '#fdf2f8', text: '#1f2937', accent: '#f9a8d4' },
    fonts: { heading: "'Cormorant Garamond', serif", body: "'Raleway', sans-serif" },
    sections: [
      {
        sectionType: 'template',
        template: {
          type: 'header',
          style: 'centered',
          logo: { text: 'Salon Elegance', hasImage: false },
          menuItems: ['Home', 'Services', 'Preise', 'Team', 'Termin buchen']
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'hero',
          style: 'classic',
          backgroundImage: 'https://images.unsplash.com/photo-1560066984-138dadb4c035?w=1600',
          overlay: 'rgba(0,0,0,0.4)',
          height: '75vh',
          content: { title: 'Schönheit beginnt hier', subtitle: 'Ihr Premium Salon für Haare, Make-up und Wellness', buttonText: 'Termin vereinbaren', buttonStyle: 'filled' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'services',
          style: 'list',
          title: 'Unsere Leistungen',
          subtitle: 'Verwöhnen Sie sich mit unseren Premium-Services',
          items: [
            { title: 'Schneiden & Styling', description: 'Professioneller Schnitt und Styling für jeden Anlass' },
            { title: 'Färben & Strähnen', description: 'Von natürlich bis kreativ - wir erfüllen Ihre Wünsche' },
            { title: 'Brautservice', description: 'Make-up und Styling für Ihren großen Tag' },
            { title: 'Wellness & Pflege', description: 'Kopfmassagen und intensive Haarpflege' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'testimonials',
          style: 'single',
          quote: 'Der beste Salon in der Stadt! Das Team ist unglaublich talentiert und die Atmosphäre ist einfach wunderbar. Ich gehe nirgendwo anders mehr hin.',
          author: 'Sophie L.',
          company: 'Kundin seit 2018'
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'contact',
          style: 'full',
          title: 'Besuchen Sie uns',
          subtitle: 'Wir freuen uns auf Sie',
          info: { address: 'Schönheitsallee 42, 10115 Berlin', phone: '+49 30 123456', email: 'hello@salon-elegance.de', hours: 'Di-Sa: 9:00 - 19:00 Uhr' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'footer',
          style: 'simple',
          logo: 'Salon Elegance',
          copyright: '© 2024 Salon Elegance. Mit Liebe gestylt.',
          links: ['Impressum', 'Datenschutz']
        }
      }
    ]
  },
  {
    id: 'theme-immobilien',
    name: 'Premium Immobilien',
    category: 'Immobilien',
    icon: Home,
    description: 'Professionelles Design für Immobilienmakler und Agenturen',
    preview: 'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=600',
    colors: { primary: '#0d9488', secondary: '#134e4a', background: '#ffffff', text: '#134e4a', accent: '#5eead4' },
    fonts: { heading: "'Playfair Display', serif", body: "'Open Sans', sans-serif" },
    sections: [
      {
        sectionType: 'template',
        template: {
          type: 'header',
          style: 'topbar',
          topbarInfo: { phone: '+49 89 123456', email: 'info@premium-immo.de', hours: 'Mo-Fr: 9-18 Uhr' },
          logo: { text: 'PREMIUM IMMOBILIEN', hasImage: false },
          menuItems: ['Startseite', 'Objekte', 'Verkaufen', 'Über uns', 'Kontakt']
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'hero',
          style: 'classic',
          backgroundImage: 'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=1600',
          overlay: 'rgba(0,0,0,0.5)',
          height: '80vh',
          content: { title: 'Ihr Traumhaus wartet', subtitle: 'Exklusive Immobilien in bester Lage - persönlich vermittelt', buttonText: 'Objekte entdecken', buttonStyle: 'filled' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'features',
          style: 'why-us',
          title: 'Warum Premium Immobilien?',
          items: [
            { icon: 'award', title: 'Expertise', description: '25+ Jahre Erfahrung' },
            { icon: 'users', title: 'Netzwerk', description: 'Exklusive Kontakte' },
            { icon: 'shield', title: 'Vertrauen', description: '100% Transparenz' },
            { icon: 'star', title: 'Service', description: 'Rundum-Betreuung' }
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'gallery',
          style: 'grid',
          title: 'Aktuelle Objekte',
          images: [
            'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=400',
            'https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=400',
            'https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?w=400',
            'https://images.unsplash.com/photo-1600573472550-8090b5e0745e?w=400',
            'https://images.unsplash.com/photo-1600047509807-ba8f99d2cdde?w=400',
            'https://images.unsplash.com/photo-1600585154526-990dced4db0d?w=400'
          ]
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'cta',
          style: 'banner',
          title: 'Sie möchten verkaufen?',
          subtitle: 'Kostenlose Immobilienbewertung durch unsere Experten',
          buttonText: 'Jetzt bewerten lassen',
          backgroundStyle: 'gradient'
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'contact',
          style: 'full',
          title: 'Kontakt aufnehmen',
          subtitle: 'Wir beraten Sie gerne persönlich',
          info: { address: 'Villenstraße 88, 80539 München', phone: '+49 89 123456', email: 'info@premium-immo.de', hours: 'Mo-Fr: 9:00 - 18:00 Uhr, Sa: nach Vereinbarung' }
        }
      },
      {
        sectionType: 'template',
        template: {
          type: 'footer',
          style: 'full',
          logo: 'PREMIUM IMMOBILIEN',
          description: 'Ihr Partner für exklusive Immobilien seit 1998.',
          links: [
            { title: 'Objekte', items: ['Kaufen', 'Mieten', 'Neubauprojekte', 'Gewerbe'] },
            { title: 'Service', items: ['Bewertung', 'Finanzierung', 'Rechtliches'] }
          ],
          copyright: '© 2024 Premium Immobilien GmbH. Alle Rechte vorbehalten.'
        }
      }
    ]
  }
];

// ============================================
// TEMPLATE SEKTIONEN (Einzeln)
// ============================================
const templateSections = {
  headers: [
    { id: 'header-classic', name: 'Header Klassisch', preview: 'Logo links, Menü rechts', template: { type: 'header', style: 'classic', logo: { text: 'FIRMENNAME', hasImage: false }, menuItems: ['Über uns', 'Leistungen', 'Galerie', 'Kontakt', 'Impressum'] } },
    { id: 'header-centered', name: 'Header Zentriert', preview: 'Logo zentriert', template: { type: 'header', style: 'centered', logo: { text: 'FIRMENNAME', hasImage: false }, menuItems: ['Start', 'Über uns', 'Leistungen', 'Portfolio', 'Kontakt'] } },
    { id: 'header-split', name: 'Header Geteilt', preview: 'Menü links & rechts', template: { type: 'header', style: 'split', logo: { text: 'LOGO', hasImage: false }, menuItemsLeft: ['Start', 'Über uns', 'Leistungen'], menuItemsRight: ['Portfolio', 'Blog', 'Kontakt'] } },
    { id: 'header-topbar', name: 'Header mit Topbar', preview: 'Kontaktinfo oben', template: { type: 'header', style: 'topbar', topbarInfo: { phone: '+49 123 456789', email: 'info@firma.de', hours: 'Mo-Fr: 9-18 Uhr' }, logo: { text: 'FIRMENNAME', hasImage: false }, menuItems: ['Start', 'Über uns', 'Leistungen', 'Kontakt'] } },
    { id: 'header-transparent', name: 'Header Transparent', preview: 'Für Hero-Bereiche', template: { type: 'header', style: 'transparent', logo: { text: 'FIRMENNAME', hasImage: false }, menuItems: ['Start', 'Über uns', 'Leistungen', 'Galerie', 'Kontakt'] } }
  ],
  heroes: [
    { id: 'hero-classic', name: 'Hero Klassisch', preview: 'Großer Titel mit Bild', template: { type: 'hero', style: 'classic', backgroundImage: 'https://images.unsplash.com/photo-1497366216548-37526070297c?w=1600', overlay: 'rgba(0,0,0,0.6)', height: '80vh', content: { title: 'HANDWERK. KUNST. PERFEKTION.', subtitle: 'Ihre Spezialisten für individuelle Lösungen', buttonText: 'Jetzt anfragen', buttonStyle: 'outline' } } },
    { id: 'hero-split', name: 'Hero Geteilt', preview: 'Bild + Text', template: { type: 'hero', style: 'split', backgroundImage: 'https://images.unsplash.com/photo-1600880292203-757bb62b4baf?w=800', content: { title: 'Willkommen bei uns', subtitle: 'Entdecken Sie unsere erstklassigen Dienstleistungen.', buttonText: 'Mehr erfahren', buttonStyle: 'filled' } } },
    { id: 'hero-centered', name: 'Hero Zentriert', preview: 'Mit Gradient', template: { type: 'hero', style: 'centered', backgroundGradient: 'linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%)', height: '70vh', content: { title: 'Innovation trifft Tradition', subtitle: 'Seit über 30 Jahren Ihr Partner', buttonText: 'Kontakt', buttonStyle: 'filled' } } },
    { id: 'hero-modern', name: 'Hero Modern', preview: 'Mit Overlay-Gradient', template: { type: 'hero', style: 'modern', backgroundImage: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?w=1600', overlay: 'linear-gradient(to right, rgba(0,0,0,0.8) 0%, rgba(0,0,0,0.4) 100%)', height: '85vh', content: { title: 'Die Zukunft beginnt heute', subtitle: 'Innovative Lösungen', buttonText: 'Starten', buttonStyle: 'gradient' } } }
  ],
  services: [
    { id: 'services-cards', name: 'Leistungen Karten', preview: '3 Karten mit Bildern', template: { type: 'services', style: 'cards', title: 'UNSERE LEISTUNGEN', items: [ { image: 'https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=400', title: 'Beratung', description: 'Individuelle Konzepte', link: 'Mehr' }, { image: 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?w=400', title: 'Umsetzung', description: 'Kreative Lösungen', link: 'Mehr' }, { image: 'https://images.unsplash.com/photo-1552664730-d307ca884978?w=400', title: 'Support', description: 'Zuverlässig', link: 'Mehr' } ] } },
    { id: 'services-icons', name: 'Leistungen Icons', preview: '4 Boxen mit Icons', template: { type: 'services', style: 'icons', title: 'Was wir bieten', items: [ { icon: 'target', title: 'Strategie', description: 'Zielgerichtete Planung' }, { icon: 'zap', title: 'Performance', description: 'Schnelle Umsetzung' }, { icon: 'shield', title: 'Sicherheit', description: 'Höchste Standards' }, { icon: 'heart', title: 'Leidenschaft', description: 'Mit Herzblut' } ] } },
    { id: 'services-list', name: 'Leistungen Liste', preview: 'Übersichtliche Liste', template: { type: 'services', style: 'list', title: 'Unser Angebot', subtitle: 'Unsere Dienstleistungen', items: [ { title: 'Webdesign', description: 'Moderne Websites' }, { title: 'Branding', description: 'Corporate Design' }, { title: 'Marketing', description: 'Online Sichtbarkeit' }, { title: 'Content', description: 'Professionelle Inhalte' } ] } }
  ],
  features: [
    { id: 'features-why', name: 'Warum Wir', preview: '4 Icons', template: { type: 'features', style: 'why-us', title: 'WARUM WIR?', items: [ { icon: 'award', title: 'Qualität', description: 'Höchste Ansprüche' }, { icon: 'users', title: 'Erfahrung', description: 'Über 30 Jahre' }, { icon: 'clock', title: 'Zuverlässig', description: 'Termintreu' }, { icon: 'star', title: 'Service', description: 'Erstklassig' } ] } },
    { id: 'features-stats', name: 'Statistiken', preview: 'Zahlen & Fakten', template: { type: 'features', style: 'stats', title: 'In Zahlen', items: [ { number: '500+', label: 'Kunden' }, { number: '30+', label: 'Jahre' }, { number: '1000+', label: 'Projekte' }, { number: '24/7', label: 'Support' } ] } },
    { id: 'features-process', name: 'Prozess', preview: 'Schritte', template: { type: 'features', style: 'process', title: 'Unser Prozess', items: [ { step: '01', title: 'Beratung', description: 'Gespräch' }, { step: '02', title: 'Konzept', description: 'Planung' }, { step: '03', title: 'Umsetzung', description: 'Arbeit' }, { step: '04', title: 'Übergabe', description: 'Fertig' } ] } }
  ],
  about: [
    { id: 'about-classic', name: 'Über Uns', preview: 'Bild mit Text', template: { type: 'about', style: 'classic', image: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?w=600', title: 'Über Uns', subtitle: 'Seit über 30 Jahren', text: 'Wir sind ein familiengeführtes Unternehmen mit Leidenschaft für Qualität.', signature: 'Max Mustermann, Gründer' } },
    { id: 'about-team', name: 'Team', preview: 'Team-Mitglieder', template: { type: 'about', style: 'team', title: 'Unser Team', members: [ { image: 'https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=300', name: 'Max Mustermann', role: 'Geschäftsführer' }, { image: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=300', name: 'Anna Schmidt', role: 'Projektleitung' }, { image: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=300', name: 'Tom Weber', role: 'Design' } ] } }
  ],
  testimonials: [
    { id: 'testimonials-cards', name: 'Kundenstimmen', preview: 'Bewertungskarten', template: { type: 'testimonials', style: 'cards', title: 'Das sagen Kunden', items: [ { text: 'Hervorragende Arbeit!', author: 'Maria S.', company: 'ABC GmbH', rating: 5 }, { text: 'Professionell und kreativ.', author: 'Thomas K.', company: 'XYZ AG', rating: 5 }, { text: 'Perfekte Zusammenarbeit.', author: 'Sandra M.', company: 'Firma', rating: 5 } ] } },
    { id: 'testimonials-single', name: 'Großes Zitat', preview: 'Einzelnes Testimonial', template: { type: 'testimonials', style: 'single', quote: 'Die beste Entscheidung! Das Team hat unsere Vision perfekt umgesetzt.', author: 'Dr. Hans Müller', company: 'Geschäftsführer, Premium AG' } }
  ],
  gallery: [
    { id: 'gallery-grid', name: 'Galerie Grid', preview: '6 Bilder', template: { type: 'gallery', style: 'grid', title: 'Unsere Arbeiten', images: [ 'https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=400', 'https://images.unsplash.com/photo-1497366216548-37526070297c?w=400', 'https://images.unsplash.com/photo-1600880292203-757bb62b4baf?w=400', 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?w=400', 'https://images.unsplash.com/photo-1552664730-d307ca884978?w=400', 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?w=400' ] } }
  ],
  contact: [
    { id: 'contact-full', name: 'Kontakt Komplett', preview: 'Formular & Info', template: { type: 'contact', style: 'full', title: 'Kontakt', subtitle: 'Wir freuen uns auf Sie', info: { address: 'Musterstraße 123, 12345 Stadt', phone: '+49 123 456789', email: 'info@beispiel.de', hours: 'Mo-Fr: 9-18 Uhr' } } },
    { id: 'contact-simple', name: 'Kontakt Einfach', preview: 'Nur Kontaktdaten', template: { type: 'contact', style: 'simple', title: 'Sprechen Sie mit uns', info: { phone: '+49 123 456789', email: 'info@beispiel.de' } } }
  ],
  cta: [
    { id: 'cta-banner', name: 'Call to Action', preview: 'Banner', template: { type: 'cta', style: 'banner', title: 'Bereit für den nächsten Schritt?', subtitle: 'Lassen Sie uns gemeinsam starten', buttonText: 'Jetzt starten', backgroundStyle: 'gradient' } },
    { id: 'cta-newsletter', name: 'Newsletter', preview: 'E-Mail Anmeldung', template: { type: 'cta', style: 'newsletter', title: 'Bleiben Sie informiert', subtitle: 'Newsletter abonnieren', buttonText: 'Anmelden', placeholder: 'Ihre E-Mail' } }
  ],
  footer: [
    { id: 'footer-full', name: 'Footer Komplett', preview: 'Mit allen Infos', template: { type: 'footer', style: 'full', logo: 'Ihr Unternehmen', description: 'Ihr Partner seit über 30 Jahren.', links: [ { title: 'Navigation', items: ['Start', 'Über uns', 'Leistungen', 'Kontakt'] }, { title: 'Rechtliches', items: ['Impressum', 'Datenschutz', 'AGB'] } ], copyright: '© 2024 Ihr Unternehmen. Alle Rechte vorbehalten.' } },
    { id: 'footer-simple', name: 'Footer Einfach', preview: 'Minimalistisch', template: { type: 'footer', style: 'simple', logo: 'Ihr Unternehmen', copyright: '© 2024 Alle Rechte vorbehalten.', links: ['Impressum', 'Datenschutz'] } }
  ]
};

// ============================================
// HAUPTKOMPONENTE
// ============================================
export default function WebsiteBuilder() {
  const [sections, setSections] = useState([]);
  const [selectedElement, setSelectedElement] = useState(null);
  const [activeTab, setActiveTab] = useState('themes');
  const [activeCategory, setActiveCategory] = useState('headers');
  const [previewMode, setPreviewMode] = useState(false);
  const [history, setHistory] = useState([]);
  const [historyIndex, setHistoryIndex] = useState(-1);
  const [uploadedImages, setUploadedImages] = useState([]);
  const [showImagePicker, setShowImagePicker] = useState(false);
  const [imagePickerCallback, setImagePickerCallback] = useState(null);
  const fileInputRef = useRef(null);
  
  const [globalStyles, setGlobalStyles] = useState({
    primaryColor: '#c9a962',
    secondaryColor: '#1a1a1a',
    backgroundColor: '#0d0d0d',
    textColor: '#ffffff',
    accentColor: '#8b7355',
    fontFamily: "'Poppins', sans-serif",
    headingFont: "'Playfair Display', serif",
    containerGap: 20,
  });

  // ============================================
  // HISTORY
  // ============================================
  const saveToHistory = useCallback((newSections) => {
    const newHistory = history.slice(0, historyIndex + 1);
    newHistory.push(JSON.stringify(newSections));
    setHistory(newHistory);
    setHistoryIndex(newHistory.length - 1);
  }, [history, historyIndex]);

  const undo = () => { if (historyIndex > 0) { setHistoryIndex(historyIndex - 1); setSections(JSON.parse(history[historyIndex - 1])); } };
  const redo = () => { if (historyIndex < history.length - 1) { setHistoryIndex(historyIndex + 1); setSections(JSON.parse(history[historyIndex + 1])); } };

  // ============================================
  // BILD UPLOAD
  // ============================================
  const handleImageUpload = (event) => {
    const files = event.target.files;
    if (files) {
      Array.from(files).forEach(file => {
        const reader = new FileReader();
        reader.onload = (e) => {
          const newImage = {
            id: Date.now() + Math.random(),
            name: file.name,
            data: e.target.result,
            size: file.size
          };
          setUploadedImages(prev => [...prev, newImage]);
          if (imagePickerCallback) {
            imagePickerCallback(e.target.result);
            setImagePickerCallback(null);
            setShowImagePicker(false);
          }
        };
        reader.readAsDataURL(file);
      });
    }
  };

  const openImagePicker = (callback) => {
    setImagePickerCallback(() => callback);
    setShowImagePicker(true);
  };

  const selectImage = (imageData) => {
    if (imagePickerCallback) {
      imagePickerCallback(imageData);
      setImagePickerCallback(null);
      setShowImagePicker(false);
    }
  };

  const deleteUploadedImage = (id) => {
    setUploadedImages(prev => prev.filter(img => img.id !== id));
  };

  // ============================================
  // THEME LADEN
  // ============================================
  const loadTheme = (theme) => {
    setGlobalStyles({
      ...globalStyles,
      primaryColor: theme.colors.primary,
      secondaryColor: theme.colors.secondary,
      backgroundColor: theme.colors.background,
      textColor: theme.colors.text,
      accentColor: theme.colors.accent,
      headingFont: theme.fonts.heading,
      fontFamily: theme.fonts.body,
    });
    
    const newSections = theme.sections.map((section, index) => ({
      ...section,
      id: Date.now() + index
    }));
    
    setSections(newSections);
    saveToHistory(newSections);
    setActiveTab('sections');
  };

  // ============================================
  // TEMPLATE & SECTION FUNKTIONEN
  // ============================================
  const addTemplate = (template) => {
    const newSection = { id: Date.now(), sectionType: 'template', ...template, customStyles: {} };
    const newSections = [...sections, newSection];
    setSections(newSections);
    saveToHistory(newSections);
  };

  const addCustomSection = (layout) => {
    const newSection = {
      id: Date.now(),
      sectionType: 'custom',
      layoutId: layout.id,
      columns: layout.columns,
      widths: layout.widths,
      containers: Array(layout.columns).fill(null).map((_, i) => ({
        id: Date.now() + i + 1,
        widgets: [],
        styles: { backgroundColor: 'transparent', padding: 20, borderRadius: 8 }
      })),
      styles: { backgroundColor: 'transparent', paddingTop: 40, paddingBottom: 40 }
    };
    const newSections = [...sections, newSection];
    setSections(newSections);
    saveToHistory(newSections);
  };

  const deleteSection = (id) => { const newSections = sections.filter(s => s.id !== id); setSections(newSections); saveToHistory(newSections); setSelectedElement(null); };
  
  const duplicateSection = (id) => {
    const section = sections.find(s => s.id === id);
    if (section) {
      const dup = JSON.parse(JSON.stringify(section));
      dup.id = Date.now();
      if (dup.containers) dup.containers = dup.containers.map((c, i) => ({ ...c, id: Date.now() + i + 1, widgets: c.widgets.map((w, j) => ({ ...w, id: Date.now() + i + j + 100 })) }));
      const idx = sections.findIndex(s => s.id === id);
      setSections([...sections.slice(0, idx + 1), dup, ...sections.slice(idx + 1)]);
    }
  };

  const moveSection = (id, dir) => {
    const idx = sections.findIndex(s => s.id === id);
    if ((dir === 'up' && idx === 0) || (dir === 'down' && idx === sections.length - 1)) return;
    const newSections = [...sections];
    const newIdx = dir === 'up' ? idx - 1 : idx + 1;
    [newSections[idx], newSections[newIdx]] = [newSections[newIdx], newSections[idx]];
    setSections(newSections);
  };

  // ============================================
  // WIDGET FUNKTIONEN
  // ============================================
  const addWidget = (containerId, sectionId, widgetType) => {
    const newWidget = {
      id: Date.now(),
      type: widgetType.id,
      content: widgetType.defaultContent,
      styles: { fontSize: widgetType.id === 'heading' ? 32 : 16, fontFamily: globalStyles.fontFamily, color: globalStyles.textColor, textAlign: 'left', fontWeight: widgetType.id === 'heading' ? 'bold' : 'normal', fontStyle: 'normal', backgroundColor: widgetType.id === 'button' ? globalStyles.primaryColor : 'transparent', padding: widgetType.id === 'button' ? 12 : 8, borderRadius: widgetType.id === 'button' ? 8 : 0, marginBottom: 16, width: '100%', height: widgetType.id === 'spacer' ? 40 : 'auto' }
    };
    const newSections = sections.map(section => {
      if (section.id === sectionId && section.sectionType === 'custom') {
        return { ...section, containers: section.containers.map(container => container.id === containerId ? { ...container, widgets: [...container.widgets, newWidget] } : container) };
      }
      return section;
    });
    setSections(newSections);
    saveToHistory(newSections);
    setSelectedElement({ type: 'widget', id: newWidget.id, sectionId, containerId });
  };

  const updateWidgetStyles = (prop, val) => {
    if (!selectedElement || selectedElement.type !== 'widget') return;
    setSections(sections.map(section => section.sectionType === 'custom' ? { ...section, containers: section.containers.map(container => ({ ...container, widgets: container.widgets.map(widget => widget.id === selectedElement.id ? { ...widget, styles: { ...widget.styles, [prop]: val } } : widget) })) } : section));
  };

  const updateWidgetContent = (val) => {
    if (!selectedElement || selectedElement.type !== 'widget') return;
    setSections(sections.map(section => section.sectionType === 'custom' ? { ...section, containers: section.containers.map(container => ({ ...container, widgets: container.widgets.map(widget => widget.id === selectedElement.id ? { ...widget, content: val } : widget) })) } : section));
  };

  const deleteWidget = () => {
    if (!selectedElement || selectedElement.type !== 'widget') return;
    const newSections = sections.map(section => section.sectionType === 'custom' ? { ...section, containers: section.containers.map(container => ({ ...container, widgets: container.widgets.filter(w => w.id !== selectedElement.id) })) } : section);
    setSections(newSections);
    saveToHistory(newSections);
    setSelectedElement(null);
  };

  const getSelectedWidget = () => {
    if (!selectedElement || selectedElement.type !== 'widget') return null;
    for (const section of sections) {
      if (section.sectionType === 'custom' && section.containers) {
        for (const container of section.containers) {
          const widget = container.widgets.find(w => w.id === selectedElement.id);
          if (widget) return widget;
        }
      }
    }
    return null;
  };

  const applyColorScheme = (scheme) => setGlobalStyles({ ...globalStyles, primaryColor: scheme.primary, secondaryColor: scheme.secondary, backgroundColor: scheme.background, textColor: scheme.text, accentColor: scheme.accent });

  // ============================================
  // RENDER FUNCTIONS (gekürzt)
  // ============================================
  const renderHeader = (section) => {
    const { template } = section;
    const s = template.style;
    
    if (s === 'classic') return (
      <header className="py-4 px-6" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-10 h-10 rounded-full flex items-center justify-center" style={{ backgroundColor: globalStyles.primaryColor + '30' }}>
              <span style={{ color: globalStyles.primaryColor, fontWeight: 'bold' }}>{template.logo.text.charAt(0)}</span>
            </div>
            <span className="text-lg font-bold tracking-wider" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.logo.text}</span>
          </div>
          <nav className="hidden md:flex items-center gap-8">
            {template.menuItems.map((item, i) => <a key={i} href="#" className="text-sm tracking-wider hover:opacity-80" style={{ color: globalStyles.textColor }}>{item.toUpperCase()}</a>)}
          </nav>
          <Menu className="md:hidden" style={{ color: globalStyles.textColor }} />
        </div>
      </header>
    );
    
    if (s === 'centered') return (
      <header className="py-6 px-6" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto text-center">
          <span className="text-2xl font-bold tracking-widest block mb-4" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.logo.text}</span>
          <nav className="flex items-center justify-center gap-8 flex-wrap">
            {template.menuItems.map((item, i) => <a key={i} href="#" className="text-sm tracking-wider hover:opacity-80" style={{ color: globalStyles.textColor }}>{item.toUpperCase()}</a>)}
          </nav>
        </div>
      </header>
    );
    
    if (s === 'topbar') return (
      <header style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="py-2 px-6 text-xs" style={{ backgroundColor: globalStyles.primaryColor + '20' }}>
          <div className="max-w-6xl mx-auto flex items-center justify-between flex-wrap gap-2">
            <div className="flex items-center gap-4">
              <span className="flex items-center gap-1" style={{ color: globalStyles.textColor }}><Phone size={12} /> {template.topbarInfo.phone}</span>
              <span className="flex items-center gap-1" style={{ color: globalStyles.textColor }}><Mail size={12} /> {template.topbarInfo.email}</span>
            </div>
            <span style={{ color: globalStyles.textColor }}>{template.topbarInfo.hours}</span>
          </div>
        </div>
        <div className="py-4 px-6">
          <div className="max-w-6xl mx-auto flex items-center justify-between">
            <span className="text-xl font-bold tracking-wider" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.logo.text}</span>
            <nav className="hidden md:flex items-center gap-8">
              {template.menuItems.map((item, i) => <a key={i} href="#" className="text-sm tracking-wider hover:opacity-80" style={{ color: globalStyles.textColor }}>{item.toUpperCase()}</a>)}
            </nav>
          </div>
        </div>
      </header>
    );
    
    if (s === 'split') return (
      <header className="py-4 px-6" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto flex items-center justify-between">
          <nav className="hidden md:flex items-center gap-6">{template.menuItemsLeft.map((item, i) => <a key={i} href="#" className="text-sm tracking-wider" style={{ color: globalStyles.textColor }}>{item.toUpperCase()}</a>)}</nav>
          <span className="text-xl font-bold tracking-widest" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.logo.text}</span>
          <nav className="hidden md:flex items-center gap-6">{template.menuItemsRight.map((item, i) => <a key={i} href="#" className="text-sm tracking-wider" style={{ color: globalStyles.textColor }}>{item.toUpperCase()}</a>)}</nav>
        </div>
      </header>
    );
    
    if (s === 'transparent') return (
      <header className="py-4 px-6 absolute top-0 left-0 right-0 z-50" style={{ backgroundColor: 'rgba(0,0,0,0.3)' }}>
        <div className="max-w-6xl mx-auto flex items-center justify-between">
          <span className="text-xl font-bold tracking-wider" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.logo.text}</span>
          <nav className="hidden md:flex items-center gap-8">{template.menuItems.map((item, i) => <a key={i} href="#" className="text-sm tracking-wider" style={{ color: '#fff' }}>{item.toUpperCase()}</a>)}</nav>
        </div>
      </header>
    );
    return null;
  };

  const renderHero = (section) => {
    const { template } = section;
    const s = template.style;
    if (s === 'classic' || s === 'modern') return (
      <div className="relative flex items-center justify-center" style={{ minHeight: template.height || '80vh', backgroundImage: `url(${template.backgroundImage})`, backgroundSize: 'cover', backgroundPosition: 'center' }}>
        <div className="absolute inset-0" style={{ background: template.overlay }} />
        <div className="relative z-10 text-center px-4 max-w-4xl mx-auto">
          <h1 className="text-4xl md:text-6xl font-bold mb-6 tracking-wide" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.content.title}</h1>
          <p className="text-lg md:text-xl mb-8 opacity-90" style={{ color: globalStyles.textColor }}>{template.content.subtitle}</p>
          <button className={`px-8 py-3 font-medium tracking-wider ${template.content.buttonStyle === 'outline' ? 'border-2 bg-transparent' : ''}`} style={{ borderColor: globalStyles.primaryColor, color: template.content.buttonStyle === 'outline' ? globalStyles.primaryColor : '#fff', backgroundColor: template.content.buttonStyle === 'filled' ? globalStyles.primaryColor : template.content.buttonStyle === 'gradient' ? undefined : 'transparent', background: template.content.buttonStyle === 'gradient' ? `linear-gradient(to right, ${globalStyles.primaryColor}, ${globalStyles.accentColor})` : undefined }}>{template.content.buttonText}</button>
        </div>
      </div>
    );
    if (s === 'split') return (
      <div className="flex flex-col md:flex-row min-h-[70vh]">
        <div className="w-full md:w-1/2 h-64 md:h-auto" style={{ backgroundImage: `url(${template.backgroundImage})`, backgroundSize: 'cover', backgroundPosition: 'center' }} />
        <div className="w-full md:w-1/2 flex items-center p-8 md:p-16" style={{ backgroundColor: globalStyles.secondaryColor }}>
          <div>
            <h1 className="text-3xl md:text-5xl font-bold mb-6" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.content.title}</h1>
            <p className="text-lg mb-8 opacity-80" style={{ color: globalStyles.textColor }}>{template.content.subtitle}</p>
            <button className="px-8 py-3 font-medium" style={{ backgroundColor: globalStyles.primaryColor, color: globalStyles.secondaryColor }}>{template.content.buttonText}</button>
          </div>
        </div>
      </div>
    );
    if (s === 'centered') return (
      <div className="flex items-center justify-center" style={{ minHeight: template.height || '70vh', background: template.backgroundGradient }}>
        <div className="text-center px-4 max-w-3xl mx-auto">
          <h1 className="text-4xl md:text-6xl font-bold mb-6" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.content.title}</h1>
          <p className="text-lg mb-8 opacity-80" style={{ color: globalStyles.textColor }}>{template.content.subtitle}</p>
          <button className="px-8 py-3 font-medium" style={{ backgroundColor: globalStyles.primaryColor, color: globalStyles.secondaryColor }}>{template.content.buttonText}</button>
        </div>
      </div>
    );
    return null;
  };

  const renderServices = (section) => {
    const { template } = section;
    if (template.style === 'cards') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-12 tracking-wider" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            {template.items.map((item, i) => (
              <div key={i} className="group overflow-hidden rounded-lg" style={{ backgroundColor: globalStyles.backgroundColor }}>
                <div className="h-48 overflow-hidden"><img src={item.image} alt={item.title} className="w-full h-full object-cover transition-transform group-hover:scale-110" /></div>
                <div className="p-6">
                  <h3 className="text-xl font-bold mb-2" style={{ color: globalStyles.primaryColor }}>{item.title}</h3>
                  <p className="mb-4 opacity-70" style={{ color: globalStyles.textColor }}>{item.description}</p>
                  <a href="#" className="inline-flex items-center gap-2 text-sm" style={{ color: globalStyles.primaryColor }}>{item.link} <ChevronRight size={16} /></a>
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    );
    if (template.style === 'icons') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.backgroundColor }}>
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-16" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            {template.items.map((item, i) => { const Icon = iconMap[item.icon] || Star; return (
              <div key={i} className="text-center">
                <div className="w-16 h-16 mx-auto mb-4 rounded-full flex items-center justify-center" style={{ backgroundColor: globalStyles.primaryColor + '20' }}><Icon size={28} style={{ color: globalStyles.primaryColor }} /></div>
                <h3 className="text-lg font-bold mb-2" style={{ color: globalStyles.textColor }}>{item.title}</h3>
                <p className="text-sm opacity-70" style={{ color: globalStyles.textColor }}>{item.description}</p>
              </div>
            ); })}
          </div>
        </div>
      </div>
    );
    if (template.style === 'list') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-4xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-4" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <p className="text-center mb-12 opacity-70" style={{ color: globalStyles.textColor }}>{template.subtitle}</p>
          <div className="space-y-6">
            {template.items.map((item, i) => (
              <div key={i} className="p-6 rounded-lg border-l-4" style={{ backgroundColor: globalStyles.backgroundColor, borderColor: globalStyles.primaryColor }}>
                <h3 className="text-xl font-bold mb-2" style={{ color: globalStyles.primaryColor }}>{item.title}</h3>
                <p className="opacity-70" style={{ color: globalStyles.textColor }}>{item.description}</p>
              </div>
            ))}
          </div>
        </div>
      </div>
    );
    return null;
  };

  const renderFeatures = (section) => {
    const { template } = section;
    if (template.style === 'why-us') return (
      <div className="py-16 px-4" style={{ backgroundColor: globalStyles.backgroundColor }}>
        <div className="max-w-6xl mx-auto">
          <h2 className="text-2xl font-bold mb-12" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            {template.items.map((item, i) => { const Icon = iconMap[item.icon] || Star; return (
              <div key={i} className="flex items-center gap-4">
                <div className="w-12 h-12 rounded-lg flex items-center justify-center" style={{ backgroundColor: globalStyles.primaryColor + '15' }}><Icon size={24} style={{ color: globalStyles.primaryColor }} /></div>
                <div><h3 className="font-bold" style={{ color: globalStyles.textColor }}>{item.title}</h3><p className="text-sm opacity-60" style={{ color: globalStyles.textColor }}>{item.description}</p></div>
              </div>
            ); })}
          </div>
        </div>
      </div>
    );
    if (template.style === 'stats') return (
      <div className="py-20 px-4" style={{ background: `linear-gradient(135deg, ${globalStyles.primaryColor}20 0%, ${globalStyles.secondaryColor} 100%)` }}>
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-16" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            {template.items.map((item, i) => <div key={i} className="text-center"><div className="text-4xl font-bold mb-2" style={{ color: globalStyles.primaryColor }}>{item.number}</div><p className="opacity-70" style={{ color: globalStyles.textColor }}>{item.label}</p></div>)}
          </div>
        </div>
      </div>
    );
    if (template.style === 'process') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-16" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="grid grid-cols-1 md:grid-cols-4 gap-8">
            {template.items.map((item, i) => <div key={i} className="text-center"><div className="text-6xl font-bold mb-4 opacity-20" style={{ color: globalStyles.primaryColor }}>{item.step}</div><h3 className="text-xl font-bold mb-2" style={{ color: globalStyles.primaryColor }}>{item.title}</h3><p className="opacity-70" style={{ color: globalStyles.textColor }}>{item.description}</p></div>)}
          </div>
        </div>
      </div>
    );
    return null;
  };

  const renderAbout = (section) => {
    const { template } = section;
    if (template.style === 'classic') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.backgroundColor }}>
        <div className="max-w-6xl mx-auto flex flex-col md:flex-row gap-12 items-center">
          <div className="w-full md:w-1/2"><img src={template.image} alt="Über uns" className="w-full rounded-lg shadow-2xl" /></div>
          <div className="w-full md:w-1/2">
            <h2 className="text-3xl font-bold mb-4" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
            <p className="text-lg mb-4 opacity-70" style={{ color: globalStyles.primaryColor }}>{template.subtitle}</p>
            <p className="mb-8 opacity-80" style={{ color: globalStyles.textColor }}>{template.text}</p>
            {template.signature && <p className="italic" style={{ color: globalStyles.primaryColor }}>— {template.signature}</p>}
          </div>
        </div>
      </div>
    );
    if (template.style === 'team') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-16" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            {template.members.map((m, i) => <div key={i} className="text-center"><div className="w-40 h-40 mx-auto mb-4 rounded-full overflow-hidden"><img src={m.image} alt={m.name} className="w-full h-full object-cover" /></div><h3 className="text-xl font-bold mb-1" style={{ color: globalStyles.textColor }}>{m.name}</h3><p className="opacity-70" style={{ color: globalStyles.primaryColor }}>{m.role}</p></div>)}
          </div>
        </div>
      </div>
    );
    return null;
  };

  const renderTestimonials = (section) => {
    const { template } = section;
    if (template.style === 'cards') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-16" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            {template.items.map((item, i) => <div key={i} className="p-8 rounded-lg" style={{ backgroundColor: globalStyles.backgroundColor }}><div className="flex gap-1 mb-4">{[...Array(item.rating)].map((_, j) => <Star key={j} size={18} fill={globalStyles.primaryColor} style={{ color: globalStyles.primaryColor }} />)}</div><p className="mb-6 italic opacity-80" style={{ color: globalStyles.textColor }}>"{item.text}"</p><p className="font-bold" style={{ color: globalStyles.textColor }}>{item.author}</p><p className="text-sm opacity-60" style={{ color: globalStyles.textColor }}>{item.company}</p></div>)}
          </div>
        </div>
      </div>
    );
    if (template.style === 'single') return (
      <div className="py-24 px-4" style={{ backgroundColor: globalStyles.backgroundColor }}>
        <div className="max-w-4xl mx-auto text-center">
          <div className="text-6xl mb-8 opacity-30" style={{ color: globalStyles.primaryColor }}>"</div>
          <p className="text-2xl mb-8 italic" style={{ color: globalStyles.textColor, fontFamily: globalStyles.headingFont }}>{template.quote}</p>
          <p className="font-bold text-lg" style={{ color: globalStyles.primaryColor }}>{template.author}</p>
          <p className="opacity-60" style={{ color: globalStyles.textColor }}>{template.company}</p>
        </div>
      </div>
    );
    return null;
  };

  const renderGallery = (section) => (
    <div className="py-20 px-4" style={{ backgroundColor: globalStyles.backgroundColor }}>
      <div className="max-w-6xl mx-auto">
        <h2 className="text-3xl font-bold text-center mb-12" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{section.template.title}</h2>
        <div className="grid grid-cols-2 md:grid-cols-3 gap-4">
          {section.template.images.map((img, i) => <div key={i} className="aspect-square overflow-hidden rounded-lg group cursor-pointer"><img src={img} alt="" className="w-full h-full object-cover transition-transform group-hover:scale-110" /></div>)}
        </div>
      </div>
    </div>
  );

  const renderContact = (section) => {
    const { template } = section;
    if (template.style === 'full') return (
      <div className="py-20 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold text-center mb-4" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <p className="text-center mb-16 opacity-70" style={{ color: globalStyles.textColor }}>{template.subtitle}</p>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-12">
            <div className="space-y-6">
              {template.info.address && <div className="flex items-start gap-4"><MapPin style={{ color: globalStyles.primaryColor }} /><div><h3 className="font-bold" style={{ color: globalStyles.textColor }}>Adresse</h3><p className="opacity-70" style={{ color: globalStyles.textColor }}>{template.info.address}</p></div></div>}
              <div className="flex items-start gap-4"><Phone style={{ color: globalStyles.primaryColor }} /><div><h3 className="font-bold" style={{ color: globalStyles.textColor }}>Telefon</h3><p className="opacity-70" style={{ color: globalStyles.textColor }}>{template.info.phone}</p></div></div>
              <div className="flex items-start gap-4"><Mail style={{ color: globalStyles.primaryColor }} /><div><h3 className="font-bold" style={{ color: globalStyles.textColor }}>E-Mail</h3><p className="opacity-70" style={{ color: globalStyles.textColor }}>{template.info.email}</p></div></div>
              {template.info.hours && <div className="flex items-start gap-4"><Clock style={{ color: globalStyles.primaryColor }} /><div><h3 className="font-bold" style={{ color: globalStyles.textColor }}>Öffnungszeiten</h3><p className="opacity-70" style={{ color: globalStyles.textColor }}>{template.info.hours}</p></div></div>}
            </div>
            <div className="p-8 rounded-lg" style={{ backgroundColor: globalStyles.backgroundColor }}>
              <div className="space-y-4">
                <input type="text" placeholder="Ihr Name" className="w-full p-3 rounded border bg-transparent" style={{ borderColor: globalStyles.primaryColor + '40', color: globalStyles.textColor }} />
                <input type="email" placeholder="Ihre E-Mail" className="w-full p-3 rounded border bg-transparent" style={{ borderColor: globalStyles.primaryColor + '40', color: globalStyles.textColor }} />
                <textarea placeholder="Ihre Nachricht" rows={4} className="w-full p-3 rounded border bg-transparent resize-none" style={{ borderColor: globalStyles.primaryColor + '40', color: globalStyles.textColor }} />
                <button className="w-full py-3 font-medium" style={{ backgroundColor: globalStyles.primaryColor, color: globalStyles.secondaryColor }}>Senden</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    );
    if (template.style === 'simple') return (
      <div className="py-16 px-4" style={{ backgroundColor: globalStyles.backgroundColor }}>
        <div className="max-w-2xl mx-auto text-center">
          <h2 className="text-3xl font-bold mb-8" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <div className="flex flex-col md:flex-row justify-center gap-8">
            <a href="#" className="flex items-center justify-center gap-3 text-lg" style={{ color: globalStyles.textColor }}><Phone style={{ color: globalStyles.primaryColor }} /> {template.info.phone}</a>
            <a href="#" className="flex items-center justify-center gap-3 text-lg" style={{ color: globalStyles.textColor }}><Mail style={{ color: globalStyles.primaryColor }} /> {template.info.email}</a>
          </div>
        </div>
      </div>
    );
    return null;
  };

  const renderCTA = (section) => {
    const { template } = section;
    if (template.style === 'banner') return (
      <div className="py-20 px-4" style={{ background: `linear-gradient(135deg, ${globalStyles.primaryColor} 0%, ${globalStyles.accentColor} 100%)` }}>
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-3xl font-bold mb-4" style={{ color: globalStyles.secondaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <p className="text-lg mb-8 opacity-80" style={{ color: globalStyles.secondaryColor }}>{template.subtitle}</p>
          <button className="px-10 py-4 font-bold" style={{ backgroundColor: globalStyles.secondaryColor, color: globalStyles.primaryColor }}>{template.buttonText}</button>
        </div>
      </div>
    );
    if (template.style === 'newsletter') return (
      <div className="py-16 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-2xl mx-auto text-center">
          <h2 className="text-2xl font-bold mb-4" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.title}</h2>
          <p className="mb-8 opacity-70" style={{ color: globalStyles.textColor }}>{template.subtitle}</p>
          <div className="flex flex-col md:flex-row gap-4 max-w-md mx-auto">
            <input type="email" placeholder={template.placeholder} className="flex-1 px-4 py-3 rounded bg-transparent border" style={{ borderColor: globalStyles.primaryColor + '40', color: globalStyles.textColor }} />
            <button className="px-6 py-3 font-medium" style={{ backgroundColor: globalStyles.primaryColor, color: globalStyles.secondaryColor }}>{template.buttonText}</button>
          </div>
        </div>
      </div>
    );
    return null;
  };

  const renderFooter = (section) => {
    const { template } = section;
    if (template.style === 'full') return (
      <footer className="py-16 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto">
          <div className="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
            <div className="md:col-span-2">
              <h3 className="text-2xl font-bold mb-4" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>{template.logo}</h3>
              <p className="opacity-70 max-w-sm" style={{ color: globalStyles.textColor }}>{template.description}</p>
            </div>
            {template.links.map((g, i) => <div key={i}><h4 className="font-bold mb-4" style={{ color: globalStyles.textColor }}>{g.title}</h4><ul className="space-y-2">{g.items.map((item, j) => <li key={j}><a href="#" className="opacity-70 hover:opacity-100" style={{ color: globalStyles.textColor }}>{item}</a></li>)}</ul></div>)}
          </div>
          <div className="pt-8 border-t text-center opacity-60" style={{ borderColor: globalStyles.primaryColor + '30', color: globalStyles.textColor }}>{template.copyright}</div>
        </div>
      </footer>
    );
    if (template.style === 'simple') return (
      <footer className="py-8 px-4" style={{ backgroundColor: globalStyles.secondaryColor }}>
        <div className="max-w-6xl mx-auto flex flex-col md:flex-row items-center justify-between gap-4">
          <span className="font-bold" style={{ color: globalStyles.primaryColor }}>{template.logo}</span>
          <div className="flex gap-6">{template.links.map((l, i) => <a key={i} href="#" className="opacity-70 hover:opacity-100 text-sm" style={{ color: globalStyles.textColor }}>{l}</a>)}</div>
          <span className="opacity-60 text-sm" style={{ color: globalStyles.textColor }}>{template.copyright}</span>
        </div>
      </footer>
    );
    return null;
  };

  const renderCustomSection = (section) => (
    <div className="py-12 px-4" style={{ backgroundColor: section.styles?.backgroundColor || 'transparent', paddingTop: section.styles?.paddingTop, paddingBottom: section.styles?.paddingBottom }}>
      <div className="max-w-6xl mx-auto flex flex-wrap" style={{ gap: globalStyles.containerGap }}>
        {section.containers.map((container, ci) => {
          const width = section.widths[ci] || '100%';
          const calcWidth = `calc(${width} - ${globalStyles.containerGap * (section.columns - 1) / section.columns}px)`;
          return (
            <div key={container.id} className={`relative rounded-lg ${!previewMode ? 'min-h-24 border-2 border-dashed border-slate-400/30 hover:border-amber-400/50' : ''}`}
              style={{ flex: `0 0 ${calcWidth}`, backgroundColor: container.styles?.backgroundColor || 'transparent', padding: container.styles?.padding, borderRadius: container.styles?.borderRadius }}
              onDragOver={e => { if (!previewMode) { e.preventDefault(); e.currentTarget.classList.add('border-amber-500', 'bg-amber-500/10'); } }}
              onDragLeave={e => e.currentTarget.classList.remove('border-amber-500', 'bg-amber-500/10')}
              onDrop={e => { if (!previewMode) { e.preventDefault(); e.currentTarget.classList.remove('border-amber-500', 'bg-amber-500/10'); try { addWidget(container.id, section.id, JSON.parse(e.dataTransfer.getData('widgetType'))); } catch {} } }}>
              {container.widgets.length === 0 && !previewMode && <div className="absolute inset-0 flex items-center justify-center text-slate-400 text-sm pointer-events-none"><div className="text-center"><Plus size={24} className="mx-auto mb-1 opacity-50" /><span>Widget hierher ziehen</span></div></div>}
              {container.widgets.map(widget => (
                <div key={widget.id} className={!previewMode ? `cursor-pointer hover:outline hover:outline-2 hover:outline-amber-400 ${selectedElement?.id === widget.id ? 'outline outline-2 outline-amber-500' : ''}` : ''}
                  onClick={e => { if (!previewMode) { e.stopPropagation(); setSelectedElement({ type: 'widget', id: widget.id, sectionId: section.id, containerId: container.id }); } }}
                  style={{ marginBottom: widget.styles.marginBottom }}>
                  {widget.type === 'heading' && <h2 style={{ fontSize: widget.styles.fontSize, fontFamily: widget.styles.fontFamily, color: widget.styles.color, textAlign: widget.styles.textAlign, fontWeight: widget.styles.fontWeight }}>{widget.content}</h2>}
                  {widget.type === 'text' && <p style={{ fontSize: widget.styles.fontSize, fontFamily: widget.styles.fontFamily, color: widget.styles.color, textAlign: widget.styles.textAlign, lineHeight: 1.6 }}>{widget.content}</p>}
                  {widget.type === 'button' && <button style={{ fontSize: widget.styles.fontSize, backgroundColor: widget.styles.backgroundColor, color: '#fff', padding: `${widget.styles.padding}px ${widget.styles.padding * 2}px`, borderRadius: widget.styles.borderRadius, border: 'none' }}>{widget.content}</button>}
                  {widget.type === 'image' && <img src={widget.content} alt="" style={{ width: widget.styles.width, borderRadius: widget.styles.borderRadius }} />}
                  {widget.type === 'spacer' && <div style={{ height: widget.styles.height }} className={!previewMode ? 'bg-slate-500/20' : ''} />}
                  {widget.type === 'divider' && <div style={{ height: 1, backgroundColor: widget.styles.color || '#e5e7eb', margin: '16px 0' }} />}
                  {widget.type === 'list' && <ul style={{ fontSize: widget.styles.fontSize, fontFamily: widget.styles.fontFamily, color: widget.styles.color, paddingLeft: 20 }}>{widget.content.split('\n').map((item, i) => <li key={i} style={{ marginBottom: 8 }}>{item}</li>)}</ul>}
                </div>
              ))}
            </div>
          );
        })}
      </div>
    </div>
  );

  const renderSection = (section) => {
    if (section.sectionType === 'custom') return renderCustomSection(section);
    switch (section.template?.type) {
      case 'header': return renderHeader(section);
      case 'hero': return renderHero(section);
      case 'services': return renderServices(section);
      case 'features': return renderFeatures(section);
      case 'about': return renderAbout(section);
      case 'testimonials': return renderTestimonials(section);
      case 'gallery': return renderGallery(section);
      case 'contact': return renderContact(section);
      case 'cta': return renderCTA(section);
      case 'footer': return renderFooter(section);
      default: return null;
    }
  };

  const categories = [
    { id: 'headers', name: 'Header', icon: Menu },
    { id: 'heroes', name: 'Hero', icon: Layout },
    { id: 'services', name: 'Leistungen', icon: Grid },
    { id: 'features', name: 'Features', icon: Star },
    { id: 'about', name: 'Über Uns', icon: Users },
    { id: 'testimonials', name: 'Referenzen', icon: Award },
    { id: 'gallery', name: 'Galerie', icon: Image },
    { id: 'contact', name: 'Kontakt', icon: Mail },
    { id: 'cta', name: 'CTA', icon: Zap },
    { id: 'footer', name: 'Footer', icon: Layers },
  ];

  const selectedWidget = getSelectedWidget();

  // ============================================
  // RENDER
  // ============================================
  return (
    <div className="h-screen flex flex-col bg-slate-900 text-white overflow-hidden">
      <style>{`@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Playfair+Display:wght@400;700&family=Montserrat:wght@400;600&family=Open+Sans:wght@400;600&family=Lato:wght@400;700&family=Merriweather:wght@400;700&family=Cormorant+Garamond:wght@400;600&family=Oswald:wght@400;600&family=Raleway:wght@400;600&display=swap');.builder-scrollbar::-webkit-scrollbar{width:6px}.builder-scrollbar::-webkit-scrollbar-track{background:rgba(0,0,0,0.2)}.builder-scrollbar::-webkit-scrollbar-thumb{background:rgba(255,255,255,0.2);border-radius:3px}`}</style>

      {/* HEADER */}
      <header className="h-14 bg-slate-800 border-b border-slate-700 flex items-center justify-between px-4 flex-shrink-0">
        <div className="flex items-center gap-3">
          <div className="w-8 h-8 rounded-lg bg-gradient-to-br from-amber-500 to-orange-600 flex items-center justify-center font-bold text-sm">WB</div>
          <span className="font-semibold text-lg tracking-tight">WebBaukasten Pro</span>
        </div>
        <div className="flex items-center gap-2">
          <button onClick={undo} disabled={historyIndex <= 0} className="p-2 rounded-lg hover:bg-slate-700 disabled:opacity-30"><Undo size={18} /></button>
          <button onClick={redo} disabled={historyIndex >= history.length - 1} className="p-2 rounded-lg hover:bg-slate-700 disabled:opacity-30"><Redo size={18} /></button>
          <div className="w-px h-6 bg-slate-600 mx-2" />
          <button onClick={() => setPreviewMode(!previewMode)} className={`px-3 py-1.5 rounded-lg flex items-center gap-2 text-sm font-medium ${previewMode ? 'bg-amber-500 text-slate-900' : 'bg-slate-700'}`}><Eye size={16} /> {previewMode ? 'Bearbeiten' : 'Vorschau'}</button>
          <button className="px-3 py-1.5 rounded-lg bg-gradient-to-r from-amber-500 to-orange-500 flex items-center gap-2 text-sm font-medium"><Download size={16} /> Export</button>
        </div>
      </header>

      {/* IMAGE PICKER MODAL */}
      {showImagePicker && (
        <div className="fixed inset-0 bg-black/80 z-50 flex items-center justify-center p-4">
          <div className="bg-slate-800 rounded-xl w-full max-w-2xl max-h-[80vh] overflow-hidden">
            <div className="p-4 border-b border-slate-700 flex items-center justify-between">
              <h3 className="font-bold text-lg">Bild auswählen</h3>
              <button onClick={() => setShowImagePicker(false)} className="p-2 hover:bg-slate-700 rounded-lg"><X size={20} /></button>
            </div>
            <div className="p-4">
              <div className="mb-4">
                <input type="file" ref={fileInputRef} onChange={handleImageUpload} accept="image/*" multiple className="hidden" />
                <button onClick={() => fileInputRef.current?.click()} className="w-full py-8 border-2 border-dashed border-slate-600 rounded-lg hover:border-amber-500 hover:bg-slate-700/50 transition-all flex flex-col items-center gap-2">
                  <Upload size={32} className="text-amber-500" />
                  <span className="font-medium">Bild hochladen</span>
                  <span className="text-sm text-slate-400">oder hierher ziehen</span>
                </button>
              </div>
              {uploadedImages.length > 0 && (
                <div>
                  <h4 className="text-sm font-medium text-slate-400 mb-3">Hochgeladene Bilder</h4>
                  <div className="grid grid-cols-4 gap-3 max-h-60 overflow-y-auto">
                    {uploadedImages.map(img => (
                      <div key={img.id} className="relative group aspect-square rounded-lg overflow-hidden cursor-pointer border-2 border-transparent hover:border-amber-500" onClick={() => selectImage(img.data)}>
                        <img src={img.data} alt={img.name} className="w-full h-full object-cover" />
                        <button onClick={(e) => { e.stopPropagation(); deleteUploadedImage(img.id); }} className="absolute top-1 right-1 p-1 bg-red-500 rounded opacity-0 group-hover:opacity-100 transition-opacity"><Trash2 size={12} /></button>
                      </div>
                    ))}
                  </div>
                </div>
              )}
              <div className="mt-4">
                <h4 className="text-sm font-medium text-slate-400 mb-3">Oder URL eingeben</h4>
                <div className="flex gap-2">
                  <input type="text" placeholder="https://beispiel.de/bild.jpg" className="flex-1 px-3 py-2 rounded-lg bg-slate-700 border border-slate-600 text-sm" id="imageUrlInput" />
                  <button onClick={() => { const url = document.getElementById('imageUrlInput').value; if (url) selectImage(url); }} className="px-4 py-2 bg-amber-500 text-slate-900 rounded-lg font-medium">Einfügen</button>
                </div>
              </div>
            </div>
          </div>
        </div>
      )}

      <div className="flex-1 flex overflow-hidden">
        {/* SIDEBAR */}
        {!previewMode && (
          <aside className="w-80 bg-slate-800 border-r border-slate-700 flex flex-col flex-shrink-0">
            <div className="flex border-b border-slate-700">
              {[
                { id: 'themes', label: 'Themes', icon: Sparkles },
                { id: 'templates', label: 'Bausteine', icon: Layout },
                { id: 'widgets', label: 'Widgets', icon: MousePointer },
                { id: 'images', label: 'Bilder', icon: Image },
                { id: 'styles', label: 'Design', icon: Palette },
              ].map(tab => (
                <button key={tab.id} onClick={() => setActiveTab(tab.id)} className={`flex-1 py-2.5 text-xs font-medium flex flex-col items-center gap-1 ${activeTab === tab.id ? 'bg-slate-700 text-white border-b-2 border-amber-500' : 'text-slate-400 hover:text-white'}`}>
                  <tab.icon size={14} />{tab.label}
                </button>
              ))}
            </div>

            <div className="flex-1 overflow-y-auto builder-scrollbar p-4">
              {/* THEMES TAB */}
              {activeTab === 'themes' && (
                <div className="space-y-4">
                  <div className="text-center py-4">
                    <Sparkles size={32} className="mx-auto mb-2 text-amber-500" />
                    <h3 className="font-bold text-lg">Fertige Website-Vorlagen</h3>
                    <p className="text-sm text-slate-400 mt-1">Wählen Sie ein Design und passen Sie es an</p>
                  </div>
                  <div className="space-y-3">
                    {websiteThemes.map(theme => (
                      <div key={theme.id} className="rounded-xl overflow-hidden bg-slate-700/50 hover:bg-slate-700 border border-slate-600 hover:border-amber-500 transition-all cursor-pointer group" onClick={() => loadTheme(theme)}>
                        <div className="h-32 relative overflow-hidden">
                          <img src={theme.preview} alt={theme.name} className="w-full h-full object-cover transition-transform group-hover:scale-110" />
                          <div className="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent" />
                          <div className="absolute bottom-2 left-3 right-3">
                            <div className="flex items-center gap-2 mb-1">
                              <theme.icon size={14} style={{ color: theme.colors.primary }} />
                              <span className="text-xs text-slate-300">{theme.category}</span>
                            </div>
                            <h4 className="font-bold">{theme.name}</h4>
                          </div>
                          <div className="absolute top-2 right-2 flex gap-1">
                            {Object.values(theme.colors).slice(0, 3).map((c, i) => <div key={i} className="w-4 h-4 rounded-full border border-white/30" style={{ backgroundColor: c }} />)}
                          </div>
                        </div>
                        <div className="p-3">
                          <p className="text-xs text-slate-400">{theme.description}</p>
                          <div className="mt-2 flex items-center justify-between">
                            <span className="text-xs text-slate-500">{theme.sections.length} Sektionen</span>
                            <span className="text-xs text-amber-500 font-medium group-hover:underline">Auswählen →</span>
                          </div>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              )}

              {/* TEMPLATES TAB */}
              {activeTab === 'templates' && (
                <div className="space-y-4">
                  <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider">Einzelne Sektionen</h3>
                  <div className="flex flex-wrap gap-1.5">
                    {categories.map(cat => <button key={cat.id} onClick={() => setActiveCategory(cat.id)} className={`px-2.5 py-1 rounded-full text-xs font-medium ${activeCategory === cat.id ? 'bg-amber-500 text-slate-900' : 'bg-slate-700 text-slate-300 hover:bg-slate-600'}`}>{cat.name}</button>)}
                  </div>
                  <div className="grid grid-cols-1 gap-2">
                    {templateSections[activeCategory]?.map(t => (
                      <button key={t.id} onClick={() => addTemplate(t)} className="p-3 rounded-lg bg-slate-700/50 hover:bg-slate-700 border border-slate-600 hover:border-amber-500 text-left group">
                        <div className="flex items-center gap-3">
                          <div className="w-9 h-9 rounded-lg bg-slate-600 flex items-center justify-center group-hover:bg-amber-500/20"><Plus size={18} className="text-amber-500" /></div>
                          <div><div className="font-medium text-sm">{t.name}</div><div className="text-xs text-slate-400">{t.preview}</div></div>
                        </div>
                      </button>
                    ))}
                  </div>
                  <div className="pt-4 border-t border-slate-700">
                    <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Leere Container</h3>
                    <div className="grid grid-cols-3 gap-2">
                      {containerLayouts.map(l => <button key={l.id} onClick={() => addCustomSection(l)} className="p-2 rounded-lg bg-slate-700/50 hover:bg-slate-700 border border-slate-600 hover:border-amber-500"><div className="text-xl mb-1">{l.icon}</div><div className="text-xs">{l.name}</div></button>)}
                    </div>
                  </div>
                </div>
              )}

              {/* WIDGETS TAB */}
              {activeTab === 'widgets' && (
                <div className="space-y-4">
                  <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider">Elemente</h3>
                  <p className="text-xs text-slate-500">Ziehen Sie Widgets in leere Container</p>
                  <div className="grid grid-cols-2 gap-2">
                    {widgetTypes.map(w => (
                      <div key={w.id} draggable onDragStart={e => e.dataTransfer.setData('widgetType', JSON.stringify(w))} className="p-3 rounded-lg bg-slate-700/50 hover:bg-slate-700 border border-slate-600 hover:border-amber-500 cursor-grab">
                        <w.icon size={20} className="mb-2 text-amber-400" /><div className="text-xs font-medium">{w.name}</div>
                      </div>
                    ))}
                  </div>
                  {selectedWidget && (
                    <div className="pt-4 border-t border-slate-700 space-y-4">
                      <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider flex items-center gap-2"><Settings size={14} /> Widget bearbeiten</h3>
                      {selectedWidget.type !== 'spacer' && selectedWidget.type !== 'divider' && (
                        <div>
                          <label className="text-xs text-slate-400 block mb-1">Inhalt</label>
                          {selectedWidget.type === 'image' ? (
                            <div className="space-y-2">
                              <div className="aspect-video rounded-lg overflow-hidden bg-slate-700"><img src={selectedWidget.content} alt="" className="w-full h-full object-cover" /></div>
                              <button onClick={() => openImagePicker((img) => updateWidgetContent(img))} className="w-full py-2 rounded-lg bg-slate-700 hover:bg-slate-600 text-sm flex items-center justify-center gap-2"><Upload size={16} /> Bild ändern</button>
                            </div>
                          ) : selectedWidget.type === 'text' || selectedWidget.type === 'list' ? (
                            <textarea value={selectedWidget.content} onChange={e => updateWidgetContent(e.target.value)} className="w-full px-3 py-2 rounded-lg bg-slate-700 border border-slate-600 text-sm resize-none" rows={3} />
                          ) : (
                            <input type="text" value={selectedWidget.content} onChange={e => updateWidgetContent(e.target.value)} className="w-full px-3 py-2 rounded-lg bg-slate-700 border border-slate-600 text-sm" />
                          )}
                        </div>
                      )}
                      {selectedWidget.type !== 'spacer' && selectedWidget.type !== 'divider' && selectedWidget.type !== 'image' && (
                        <>
                          <div><label className="text-xs text-slate-400 block mb-1">Schriftart</label><select value={selectedWidget.styles.fontFamily} onChange={e => updateWidgetStyles('fontFamily', e.target.value)} className="w-full px-3 py-2 rounded-lg bg-slate-700 border border-slate-600 text-sm">{fontOptions.map(f => <option key={f.name} value={f.value}>{f.name}</option>)}</select></div>
                          <div><label className="text-xs text-slate-400 block mb-1">Größe: {selectedWidget.styles.fontSize}px</label><input type="range" min="10" max="72" value={selectedWidget.styles.fontSize} onChange={e => updateWidgetStyles('fontSize', parseInt(e.target.value))} className="w-full accent-amber-500" /></div>
                          <div><label className="text-xs text-slate-400 block mb-1">Formatierung</label><div className="flex gap-1">
                            <button onClick={() => updateWidgetStyles('fontWeight', selectedWidget.styles.fontWeight === 'bold' ? 'normal' : 'bold')} className={`p-2 rounded ${selectedWidget.styles.fontWeight === 'bold' ? 'bg-amber-500 text-slate-900' : 'bg-slate-700'}`}><Bold size={14} /></button>
                            <button onClick={() => updateWidgetStyles('fontStyle', selectedWidget.styles.fontStyle === 'italic' ? 'normal' : 'italic')} className={`p-2 rounded ${selectedWidget.styles.fontStyle === 'italic' ? 'bg-amber-500 text-slate-900' : 'bg-slate-700'}`}><Italic size={14} /></button>
                            <div className="w-px bg-slate-600 mx-1" />
                            {['left', 'center', 'right'].map(a => <button key={a} onClick={() => updateWidgetStyles('textAlign', a)} className={`p-2 rounded ${selectedWidget.styles.textAlign === a ? 'bg-amber-500 text-slate-900' : 'bg-slate-700'}`}>{a === 'left' ? <AlignLeft size={14} /> : a === 'center' ? <AlignCenter size={14} /> : <AlignRight size={14} />}</button>)}
                          </div></div>
                        </>
                      )}
                      {selectedWidget.type !== 'spacer' && selectedWidget.type !== 'divider' && selectedWidget.type !== 'image' && (
                        <div><label className="text-xs text-slate-400 block mb-1">{selectedWidget.type === 'button' ? 'Button-Farbe' : 'Textfarbe'}</label><input type="color" value={selectedWidget.type === 'button' ? selectedWidget.styles.backgroundColor : selectedWidget.styles.color} onChange={e => updateWidgetStyles(selectedWidget.type === 'button' ? 'backgroundColor' : 'color', e.target.value)} className="w-10 h-10 rounded cursor-pointer" /></div>
                      )}
                      {selectedWidget.type === 'spacer' && <div><label className="text-xs text-slate-400 block mb-1">Höhe: {selectedWidget.styles.height}px</label><input type="range" min="10" max="200" value={selectedWidget.styles.height} onChange={e => updateWidgetStyles('height', parseInt(e.target.value))} className="w-full accent-amber-500" /></div>}
                      <button onClick={deleteWidget} className="w-full py-2 rounded-lg bg-red-500/20 text-red-400 hover:bg-red-500/30 text-sm font-medium flex items-center justify-center gap-2"><Trash2 size={16} /> Löschen</button>
                    </div>
                  )}
                </div>
              )}

              {/* IMAGES TAB */}
              {activeTab === 'images' && (
                <div className="space-y-4">
                  <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider">Bilderverwaltung</h3>
                  <input type="file" ref={fileInputRef} onChange={handleImageUpload} accept="image/*" multiple className="hidden" />
                  <button onClick={() => fileInputRef.current?.click()} className="w-full py-6 border-2 border-dashed border-slate-600 rounded-lg hover:border-amber-500 hover:bg-slate-700/50 flex flex-col items-center gap-2">
                    <Upload size={28} className="text-amber-500" /><span className="font-medium text-sm">Bilder hochladen</span>
                  </button>
                  {uploadedImages.length > 0 ? (
                    <div className="space-y-3">
                      <h4 className="text-xs font-medium text-slate-400">Ihre Bilder ({uploadedImages.length})</h4>
                      <div className="grid grid-cols-2 gap-2">
                        {uploadedImages.map(img => (
                          <div key={img.id} className="relative group aspect-square rounded-lg overflow-hidden border border-slate-600">
                            <img src={img.data} alt={img.name} className="w-full h-full object-cover" />
                            <div className="absolute inset-0 bg-black/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                              <button onClick={() => deleteUploadedImage(img.id)} className="p-2 bg-red-500 rounded-lg"><Trash2 size={16} /></button>
                            </div>
                            <div className="absolute bottom-0 left-0 right-0 bg-black/60 p-1"><span className="text-xs truncate block">{img.name}</span></div>
                          </div>
                        ))}
                      </div>
                    </div>
                  ) : (
                    <div className="text-center py-8 text-slate-500"><FolderOpen size={40} className="mx-auto mb-2 opacity-50" /><p className="text-sm">Noch keine Bilder hochgeladen</p></div>
                  )}
                </div>
              )}

              {/* STYLES TAB */}
              {activeTab === 'styles' && (
                <div className="space-y-6">
                  <div>
                    <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Farbschemata</h3>
                    <div className="grid grid-cols-2 gap-2">
                      {colorSchemes.map(s => <button key={s.name} onClick={() => applyColorScheme(s)} className="p-2 rounded-lg bg-slate-700/50 hover:bg-slate-700 border border-slate-600 hover:border-amber-500"><div className="flex gap-1 mb-1">{[s.primary, s.secondary, s.background].map((c, i) => <div key={i} className="w-4 h-4 rounded-full" style={{ backgroundColor: c }} />)}</div><div className="text-xs">{s.name}</div></button>)}
                    </div>
                  </div>
                  <div>
                    <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Eigene Farben</h3>
                    <div className="space-y-3">
                      {[{ key: 'primaryColor', label: 'Primär' }, { key: 'secondaryColor', label: 'Sekundär' }, { key: 'backgroundColor', label: 'Hintergrund' }, { key: 'textColor', label: 'Text' }, { key: 'accentColor', label: 'Akzent' }].map(item => (
                        <div key={item.key} className="flex items-center gap-2">
                          <input type="color" value={globalStyles[item.key]} onChange={e => setGlobalStyles({ ...globalStyles, [item.key]: e.target.value })} className="w-8 h-8 rounded cursor-pointer" />
                          <div className="flex-1"><label className="text-xs text-slate-400">{item.label}</label><input type="text" value={globalStyles[item.key]} onChange={e => setGlobalStyles({ ...globalStyles, [item.key]: e.target.value })} className="w-full px-2 py-1 rounded bg-slate-700 border border-slate-600 text-xs" /></div>
                        </div>
                      ))}
                    </div>
                  </div>
                  <div>
                    <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Schriftarten</h3>
                    <div className="space-y-3">
                      <div><label className="text-xs text-slate-400 block mb-1">Überschriften</label><select value={globalStyles.headingFont} onChange={e => setGlobalStyles({ ...globalStyles, headingFont: e.target.value })} className="w-full px-3 py-2 rounded bg-slate-700 border border-slate-600 text-sm">{fontOptions.map(f => <option key={f.name} value={f.value}>{f.name}</option>)}</select></div>
                      <div><label className="text-xs text-slate-400 block mb-1">Fließtext</label><select value={globalStyles.fontFamily} onChange={e => setGlobalStyles({ ...globalStyles, fontFamily: e.target.value })} className="w-full px-3 py-2 rounded bg-slate-700 border border-slate-600 text-sm">{fontOptions.map(f => <option key={f.name} value={f.value}>{f.name}</option>)}</select></div>
                    </div>
                  </div>
                  {/* Sektionen Liste */}
                  {sections.length > 0 && (
                    <div className="pt-4 border-t border-slate-700">
                      <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Sektionen ({sections.length})</h3>
                      <div className="space-y-2">
                        {sections.map((s, i) => (
                          <div key={s.id} className="p-2 rounded-lg bg-slate-700/50 border border-slate-600">
                            <div className="flex items-center justify-between mb-2">
                              <span className="text-xs font-medium capitalize">{s.sectionType === 'custom' ? `Container` : `${s.template?.type}`}</span>
                            </div>
                            <div className="flex gap-1">
                              <button onClick={() => moveSection(s.id, 'up')} disabled={i === 0} className="p-1 rounded bg-slate-600 hover:bg-slate-500 disabled:opacity-30 text-xs">↑</button>
                              <button onClick={() => moveSection(s.id, 'down')} disabled={i === sections.length - 1} className="p-1 rounded bg-slate-600 hover:bg-slate-500 disabled:opacity-30 text-xs">↓</button>
                              <button onClick={() => duplicateSection(s.id)} className="p-1 rounded bg-slate-600 hover:bg-slate-500"><Copy size={10} /></button>
                              <button onClick={() => deleteSection(s.id)} className="p-1 rounded bg-red-500/20 text-red-400"><Trash2 size={10} /></button>
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>
                  )}
                </div>
              )}
            </div>
          </aside>
        )}

        {/* MAIN PREVIEW */}
        <main className="flex-1 overflow-y-auto builder-scrollbar" style={{ backgroundColor: globalStyles.backgroundColor, fontFamily: globalStyles.fontFamily }}>
          {sections.length === 0 ? (
            <div className="min-h-full flex items-center justify-center p-8">
              <div className="text-center max-w-3xl">
                <div className="w-24 h-24 mx-auto mb-6 rounded-full flex items-center justify-center" style={{ backgroundColor: globalStyles.primaryColor + '20' }}>
                  <Sparkles size={48} style={{ color: globalStyles.primaryColor }} />
                </div>
                <h2 className="text-3xl font-bold mb-4" style={{ color: globalStyles.primaryColor, fontFamily: globalStyles.headingFont }}>Willkommen beim WebBaukasten</h2>
                <p className="mb-8 opacity-70 text-lg" style={{ color: globalStyles.textColor }}>Wählen Sie ein fertiges Theme oder erstellen Sie Ihre Website Schritt für Schritt</p>
                <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
                  {websiteThemes.slice(0, 3).map(theme => (
                    <div key={theme.id} className="rounded-xl overflow-hidden cursor-pointer group border-2 border-transparent hover:border-amber-500 transition-all" onClick={() => loadTheme(theme)}>
                      <div className="h-32 relative overflow-hidden">
                        <img src={theme.preview} alt={theme.name} className="w-full h-full object-cover transition-transform group-hover:scale-110" />
                        <div className="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent" />
                        <div className="absolute bottom-2 left-3 right-3">
                          <h4 className="font-bold text-white text-sm">{theme.name}</h4>
                          <p className="text-xs text-slate-300">{theme.category}</p>
                        </div>
                      </div>
                    </div>
                  ))}
                </div>
                <button onClick={() => setActiveTab('themes')} className="px-6 py-3 font-medium transition-transform hover:scale-105" style={{ backgroundColor: globalStyles.primaryColor, color: globalStyles.secondaryColor }}>
                  Alle Themes ansehen
                </button>
              </div>
            </div>
          ) : (
            <div>
              {sections.map((section, index) => (
                <div key={section.id} className={`relative group ${!previewMode ? 'hover:ring-2 hover:ring-amber-500/50' : ''}`}>
                  {!previewMode && <div className="absolute top-2 left-2 z-20 opacity-0 group-hover:opacity-100 transition-opacity"><span className="px-2 py-1 bg-amber-500 text-slate-900 text-xs rounded font-medium capitalize">{section.sectionType === 'custom' ? 'Container' : section.template?.type}</span></div>}
                  {renderSection(section)}
                </div>
              ))}
              {!previewMode && <div className="flex justify-center py-12"><button onClick={() => setActiveTab('templates')} className="px-8 py-4 bg-slate-800 text-white rounded-xl hover:bg-slate-700 flex items-center gap-3 shadow-xl"><Plus size={24} /> Weitere Sektion</button></div>}
            </div>
          )}
        </main>
      </div>
    </div>
  );
}
