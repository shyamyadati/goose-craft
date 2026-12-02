# A parent's spec

A parent's spec is shorter than a child's. It holds what no single child holds.

- **The decisions every child follows**, under `## Decisions every child
  follows`. A child reads them before it builds. Without them, each child
  decides again, and the decisions differ.
- **The criteria for the whole.** Each states an outcome that only the finished
  set of children produces. A criterion that one child proves belongs in that
  child.
  A criterion may follow a milestone. Write `(after: <milestone>)` between its
  id and its Given, as in `` `AC-12-01` (after: Core) (proof: screenshot)
  Given ... ``. An agent verifies it in the running product when the children
  of that milestone have shipped. A criterion with no note, or that names the
  last milestone, is verified when every child of the plan has shipped. The
  name must match a milestone of the plan, without regard to case.
- **The order.** State which child waits on which, and why. Two children that
  change the same area wait on each other, so that they never build at once.
- **The milestones.** Each names a point where a person can check part of the
  work, and the children it holds. A milestone that no criterion follows is
  not verified and holds no later child. A child waits on the verification of
  each earlier milestone that a criterion follows. A child never waits on a
  child of a later milestone, directly or through other children.

Write the children first. When a child's spec cannot stand alone, the split is
wrong, so draw it again. The child that the others depend on goes first and
carries what they share.

The parent's summary still states its size and what it waits on. Its size is
the number of children and the number of criteria for the whole.
