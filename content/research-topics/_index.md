---
title: 'Research Topics'
date: 2026-09-08
type: landing

sections:
  - block: markdown
    content:
      title: ''
      text: |-
        # Research Topics

        Short introductions to our research directions, written for readers who
        want the main idea before going into the technical details. Each topic
        names the related publication or preprint.
    design:
      columns: '1'

  - block: features
    id: topics
    content:
      title: ''
      items:
        - name: State dimension for selective forgetting
          icon: hero/circle-stack
          image: selected-topics/selective-forgetting-state-dimension.svg
          description: |-
            Recurrent models can use an input to decide how quickly stored
            information should fade. How much state is needed to reproduce this
            selective forgetting if the recurrent dynamics and write rule must
            remain fixed? This preprint studies that question for a specified
            family of selector sequences and approximation criterion. When the
            decay rate can depend on the input, the target forgetting process can
            be represented with a single state variable. The preprint then proves
            a lower bound on how many state variables are needed to approximate
            that same process when both the transition and write rules are fixed.
            This comparison isolates the
            representational cost of selective forgetting within this model class;
            it does not claim a
            lower bound for complete architectures such as Mamba or for learned
            task performance in general.<br><br>
            Related preprint:<br>
            <strong>The State Dimension Required to Approximate Selective
            Forgetting with Fixed Recurrent Dynamics</strong><br>
            DOI: <a href="https://doi.org/10.2139/ssrn.7774139" target="_blank" rel="noopener">10.2139/ssrn.7774139</a> ·
            <a href="https://github.com/jkoba0512/selective-forgetting-figure1" target="_blank" rel="noopener">Code</a>
        - name: Task-compatible active calibration and terminal feasibility
          icon: hero/viewfinder-circle
          image: selected-topics/terminal-controllability-active-calibration.svg
          description: |-
            A robot can learn its own body accurately and still fail the task it
            was learning for. Two studies examine this gap, from unknown link
            lengths to uncertain masses and inertias. Both ask how a robot can
            gather information through movement while preserving its ability to
            finish the task.<br><br>
            The first study considers geometric calibration in a redundant planar
            arm. Planning exploratory motion several steps ahead makes unknown
            link lengths identifiable while limiting task drift. Across 50 seeds,
            calibration failures disappear, but reaching failures remain: accurate
            parameters do not guarantee that the arm can reach the goal within
            the available time. A short rollout from the post-calibration state
            separates successes from failures better than parameter error or
            static singularity measures. Longer execution and null-space posture
            regularization together remove the remaining failures in the tested
            conditions.<br><br>
            The second study extends the question to inertial self-calibration
            in simulations of planar arms and a seven-degree-of-freedom KUKA LBR
            iiwa. It separates the parameter combinations that can be identified,
            the information obtainable through task-compatible excitation, and
            the feasibility of the final reach-and-hold maneuver. Null-space
            motion preserves essentially all free-excitation information in the
            redundant planar arm, while acceleration-estimation bias limits gains
            in the iiwa. Even a well-calibrated model can fail under torque, time,
            and velocity limits. A terminal-feasibility risk that accounts for
            velocity predicts these failures better than calibration error alone.
            Together, the studies show why self-calibration must assess both what
            the robot has learned and whether its current state and constraints
            still allow it to finish the task.<br><br>
            Related publication:<br>
            <strong>When Identifiability Is Not Enough: Terminal Controllability
            in Task-Compatible Active Calibration</strong><br>
            DOI: <a href="https://doi.org/10.1109/LRA.2026.3719194" target="_blank" rel="noopener">10.1109/LRA.2026.3719194</a><br><br>
            Related preprint:<br>
            <strong>Active Inertial Self-Calibration Beyond Identifiability:
            Task-Compatible Excitation and Terminal Feasibility</strong><br>
            DOI: <a href="https://doi.org/10.2139/ssrn.7507404" target="_blank" rel="noopener">10.2139/ssrn.7507404</a>
        - name: Reliability-dependent sensory reweighting in quiet standing
          icon: hero/scale
          image: selected-topics/quiet-standing-sensory-reweighting.svg
          description: |-
            Quiet standing depends on continuously deciding how much to trust
            vestibular, proprioceptive, and visual information. When one channel
            becomes unreliable, such as vision during a misleading visual
            perturbation, the nervous system should reduce that channel's influence
            without discarding the rest of the control loop. Posturography
            experiments have long characterized this reweighting, but a compact
            mathematical account of how sensory reliability travels from state
            estimation to postural action has been missing. This research provides
            one. A one-link inverted pendulum estimates its posture and selects
            ankle torque through a single free-energy objective, weighting each
            channel's prediction error by a precision that expresses how far that
            channel is trusted. The revised model includes intrinsic ankle
            stiffness. Its fixed-point analysis predicts the steady posture and
            linear stability from sensory precisions, goal dynamics, and stiffness.
            The perturbation itself is applied as a misleading
            signal in one channel; the sensory context — that this channel is now
            unreliable — enters the model only through that channel's precision,
            while the body dynamics and the upright goal are held fixed. A fixed-
            point analysis then yields closed-form predictions for the belief bias a
            perturbation induces, each channel's contribution to the state update,
            and the resulting posture shift. Closed-loop simulations confirm them:
            lowering an unreliable channel's precision cuts perturbation-driven
            postural shifts by about 82%, as the analysis predicts, and the
            reduction appears in that channel's contribution to belief updating, so
            the reweighting happens in belief updating rather than in the choice of
            action. Across 115 trials, settled equilibria matched predictions within
            0.001 degrees. Intrinsic stiffness bounded the effect for physical
            support tilts, and a within-trial precision switch confirmed that belief
            updating carries the change to ankle torque. A graded mapping from
            reliability to precision controls a channel's influence smoothly,
            whereas reducing every precision at once
            does not have the same effect: reweighting is relative and channel-
            selective rather than an overall damping of the senses.<br><br>
            Related preprint:<br>
            <strong>A Mathematical Model of Reliability-Dependent Sensory
            Reweighting in Quiet Standing</strong><br>
            DOI: <a href="https://doi.org/10.64898/2026.06.23.733972" target="_blank" rel="noopener">10.64898/2026.06.23.733972</a>
        - name: Reach-and-hold posture stabilization
          icon: hero/hand-raised
          image: selected-topics/reach-and-hold-posture-stabilization.svg
          description: |-
            Whether fixed-parameter feedback can hold the hand near a target depends
            on the arm's musculoskeletal properties and the controller. In the
            34-muscle MyoSuite myoArm, a predefined grid search found 163 settings
            that met the near-target criteria. Selected settings also held the hand
            through three windows of
            18.6-second runs from nine nearby starting states. These are hand holds,
            not exact joint-posture holds, and the tested controllers use static
            plant information. In a transfer test, selected settings were also
            evaluated on a 63-muscle model: 18 of 99 settings met the primary
            criterion across all 38 joints; 89 of 99 met a prespecified secondary
            criterion over the 20 joints shared by both models. Separate tests at
            verified static equilibria found growing open-loop perturbations in two
            rigid-model settings when excitation was fixed at the holding
            activation. Together, these simulations characterize the conditions
            where fixed-parameter feedback maintained near-target hand holding
            across two musculoskeletal models and the open-loop mechanics in
            selected rigid-model settings.<br><br>
            Related preprint:<br>
            <strong>Fixed-parameter feedback can hold the hand near a target under
            gravity in two musculoskeletal arm models</strong><br>
            DOI: <a href="https://doi.org/10.64898/2026.06.15.732510" target="_blank" rel="noopener">10.64898/2026.06.15.732510</a> ·
            <a href="https://www.biorxiv.org/content/10.64898/2026.06.15.732510v2" target="_blank" rel="noopener">bioRxiv version 2</a>
        - name: Readout adaptation and retained compensation
          icon: hero/bolt
          image: selected-topics/climbing-fiber-readout-adaptation.svg
          description: |-
            When an arm adapts to a force that deflects its movement, an after-effect
            can reveal that the controller retained a learned change. This study
            asks what that after-effect says about the learned compensation, and
            whether useful performance remains when learning stops. In simulations
            of a torque-driven two-link arm reaching in eight directions under
            velocity-dependent sideways forces, only a linear torque readout adapts;
            its feature-generating network stays fixed. We compare six implementations
            using three continuous-time network configurations, including sparse
            neural-circuit-policy wiring, an echo-state network, and radial-basis
            features, with LMS or RLS readout updates. Learning rates are selected
            on three model initializations and evaluated on ten separate
            initializations under three force fields. All six improve tracking over
            their fixed-readout baselines and meet the study's after-effect
            criterion in every evaluation run. The study also measures how closely
            the learned output change matches ideal compensation and tests the final
            readout with updates stopped. In that test, tracking error is 40–97%
            lower than for the corresponding pre-adaptation controllers. Because
            preparation and hyperparameters differ, the comparison characterizes
            complete implementations rather than isolating the effect of feature
            type or update rule alone.<br><br>
            Related preprint:<br>
            <strong>Readout adaptation in simulated arm reaching: learned
            compensation and performance after updates stop</strong><br>
            DOI: <a href="https://doi.org/10.64898/2026.06.11.731593" target="_blank" rel="noopener">10.64898/2026.06.11.731593</a>
        - name: Learning source weights for target-position estimation
          icon: hero/adjustments-horizontal
          image: selected-topics/adaptive-sensory-weighting.svg
          description: |-
            How should we combine uncertain measurements of an object's location
            when their reliability changes? This study compares a method that
            uses the same <strong>learned weights</strong> for all inputs during
            evaluation with a method that computes weights from the current inputs
            using a <strong>learned rule</strong>. In simulations, a target stays
            fixed within each trial, and the estimator combines the current
            measurement with the mean of three initial measurements using weighted
            integration. Learning uses noisy reference
            measurements; the estimator receives no true target positions.
            Calibration, training, validation, and independent evaluation are
            repeated 100 times in each of four error conditions. Recalibration and
            fixed-weight learning explain most of the improvement over earlier
            supplied weights under reduced measurement accuracy and temporal
            correlation. With occasional large measurement errors, input-dependent
            weighting reduces mean squared error by 4.05% relative to learned
            fixed weights and assigns less weight, on average, to measurements
            with added offsets. Its additional benefit is below 0.5% under
            independent errors and reduced current accuracy, while fixed weights
            have slightly lower mean error under temporal correlation. Longer
            observation histories perform better in several conditions. The study
            shows the benefits and limits of recalibration, input-dependent
            weighting, and observation history within these measurement models;
            shared coordinate bias and correlated reference errors limit
            conclusions about physical accuracy.<br><br>
            Related preprint:<br>
            <strong>Learning source weights for target-position estimation:
            comparing fixed weights and an input-dependent rule</strong><br>
            DOI: <a href="https://doi.org/10.64898/2026.06.08.730995" target="_blank" rel="noopener">10.64898/2026.06.08.730995</a>
    design:
      layout: grid
---
