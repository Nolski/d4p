---
layout: default
title: Integration
description: How our Digital Public Goods work together as integrated Digital Public Infrastructure
---

<section class="page-header">
    <div class="container">
        <h1 class="page-title">Integrated Digital Public Infrastructure</h1>
        <p class="page-subtitle">How our platforms work together to accelerate climate action</p>
    </div>
</section>

<section class="content-section">
    <div class="container">
        <div class="content-wrapper">
            <article class="content-article">
                <h2>Why Integration Matters</h2>
                <p>
                    While each platform can operate independently, their true power emerges when they work together as an integrated Digital Public Infrastructure. Integration enables shared services, automated workflows, and unified reporting that accelerate climate action while reducing costs and complexity.
                </p>
                
                <h2>Shared Foundation Services</h2>
                <p>
                    When integrated, these platforms can share common infrastructure:
                </p>
                
                <div class="integration-services">
                    <div class="service-item">
                        <h3>1. Identity & Access Management</h3>
                        <p>
                            A unified identity system allows users to access all platforms with a single login, reducing complexity and improving security. Users can seamlessly move between Monbo, PES, Carbon Registry, and NCTP without managing multiple accounts.
                        </p>
                    </div>
                    
                    <div class="service-item">
                        <h3>2. Geospatial Services</h3>
                        <p>
                            Shared geospatial capabilities enable all platforms to visualize and analyze location-based data consistently, from farm boundaries to project locations to contracted areas. This eliminates duplication and ensures consistent mapping across all tools.
                        </p>
                    </div>
                    
                    <div class="service-item">
                        <h3>3. Payment Infrastructure</h3>
                        <p>
                            Payment capabilities from PES can be extended to support carbon credit purchases, climate action incentives, and other climate finance flows across all platforms. This creates a unified payment system for all climate-related transactions.
                        </p>
                    </div>
                    
                    <div class="service-item">
                        <h3>4. Data Exchange & Registry</h3>
                        <p>
                            A unified registry can connect data from all platforms, enabling cross-platform queries and unified reporting. This creates a single source of truth for climate actions across all tools.
                        </p>
                    </div>
                </div>
                
                <h2>Integrated Workflows</h2>
                <p>
                    Integration enables powerful automated workflows that reduce manual work and improve efficiency:
                </p>
                
                <div class="workflow-examples">
                    <div class="workflow-example">
                        <h3>Example 1: Deforestation-Free Carbon Credits</h3>
                        <ol>
                            <li>A project developer submits a carbon project in the Carbon Registry</li>
                            <li>The project location is automatically validated against deforestation data in Monbo</li>
                            <li>If deforestation-free validation passes, the project is automatically qualified for credit issuance</li>
                            <li>This creates a seamless, verifiable link between deforestation compliance and carbon credits</li>
                        </ol>
                    </div>
                    
                    <div class="workflow-example">
                        <h3>Example 2: Environmental Services to Carbon Credits</h3>
                        <ol>
                            <li>A community enters into a PES contract for forest conservation</li>
                            <li>The contract area is monitored and validated through PES</li>
                            <li>Upon successful compliance, the environmental service could be converted to carbon credits in the Carbon Registry</li>
                            <li>Payments for compliance are processed through the shared payment infrastructure</li>
                        </ol>
                    </div>
                    
                    <div class="workflow-example">
                        <h3>Example 3: Climate Action to Carbon Markets</h3>
                        <ol>
                            <li>A government tracks a climate action in NCTP</li>
                            <li>The action includes a carbon project component</li>
                            <li>The project is automatically synchronized with the Carbon Registry</li>
                            <li>Progress on the action is tracked in NCTP while credits are managed in the Registry</li>
                            <li>All data flows into unified reporting for international compliance</li>
                        </ol>
                    </div>
                    
                    <div class="workflow-example">
                        <h3>Example 4: Unified Climate Reporting</h3>
                        <ol>
                            <li>Climate actions from NCTP, carbon projects from the Registry, environmental services from PES, and deforestation validations from Monbo are all aggregated</li>
                            <li>A unified dashboard shows the complete picture of a country's climate action</li>
                            <li>Standardized reports (CTF, AEF) are generated automatically for international submissions</li>
                            <li>This reduces duplication and ensures consistency across reporting</li>
                        </ol>
                    </div>
                </div>
                
                <h2>Benefits of Integration</h2>
                
                <div class="benefits-grid">
                    <div class="benefit-card">
                        <h3>For Governments</h3>
                        <ul>
                            <li><strong>Reduced Costs</strong>: Shared infrastructure reduces duplication and maintenance costs</li>
                            <li><strong>Improved Efficiency</strong>: Automated workflows reduce manual data entry and errors</li>
                            <li><strong>Better Decision-Making</strong>: Unified data enables comprehensive analytics and insights</li>
                            <li><strong>Enhanced Transparency</strong>: Consistent data formats and reporting improve accountability</li>
                        </ul>
                    </div>
                    
                    <div class="benefit-card">
                        <h3>For Stakeholders</h3>
                        <ul>
                            <li><strong>Simplified Access</strong>: Single sign-on and unified interfaces reduce complexity</li>
                            <li><strong>Faster Processes</strong>: Automated workflows accelerate approvals and payments</li>
                            <li><strong>Better Verification</strong>: Cross-platform validation increases trust and credibility</li>
                            <li><strong>More Opportunities</strong>: Integration enables new use cases and value creation</li>
                        </ul>
                    </div>
                    
                    <div class="benefit-card">
                        <h3>For Citizens</h3>
                        <ul>
                            <li><strong>Greater Transparency</strong>: Public access to integrated data enables accountability</li>
                            <li><strong>Better Outcomes</strong>: More efficient systems lead to better climate action results</li>
                            <li><strong>Economic Opportunities</strong>: Integrated systems enable new economic models (carbon markets, ecosystem services)</li>
                        </ul>
                    </div>
                </div>
                
                <h2>Technical Architecture</h2>
                <p>
                    All four platforms share common technical foundations that enable integration:
                </p>
                <ul>
                    <li><strong>RESTful APIs</strong>: All platforms expose standardized APIs for integration</li>
                    <li><strong>Open Standards</strong>: Support for international standards (OAuth2, OpenID Connect, GeoJSON, etc.)</li>
                    <li><strong>Containerized Deployment</strong>: Docker-based deployment enables flexible infrastructure</li>
                    <li><strong>Database Technologies</strong>: PostgreSQL with PostGIS for geospatial data</li>
                    <li><strong>Open Source</strong>: All platforms are open source, enabling customization and integration</li>
                </ul>
                
                <h2>Implementation Approach</h2>
                <p>
                    Countries can implement these platforms in different ways:
                </p>
                
                <div class="implementation-options">
                    <div class="option-card">
                        <h3>Standalone Deployment</h3>
                        <p>
                            Each platform can be deployed independently to address specific needs. This is a good starting point for countries new to digital climate governance.
                        </p>
                    </div>
                    
                    <div class="option-card">
                        <h3>Gradual Integration</h3>
                        <p>
                            Start with one platform and gradually add integration layers and additional platforms as requirements evolve. This allows for incremental adoption and learning.
                        </p>
                    </div>
                    
                    <div class="option-card">
                        <h3>Full Integration</h3>
                        <p>
                            Deploy all platforms with full integration from the start. This provides maximum benefits but requires more upfront planning and resources.
                        </p>
                    </div>
                </div>
                
                <div class="callout-box">
                    <h3>Learn More</h3>
                    <p>
                        For detailed technical information about integration, see our <a href="/DPI_INTEGRATION_CONCEPT.md">DPI Integration Concept Document</a>.
                    </p>
                </div>
            </article>
        </div>
    </div>
</section>
